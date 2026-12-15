<script setup lang="ts">
/**
 * VisualEditor edit mode with Suggestion Mode and Edit Check.
 *
 * - The article HTML is edited in place (`contenteditable`); suggestions are
 *   live DOM `Range`s, so they follow the text as people type.
 * - Highlights are drawn as an overlay of the ranges' client rects (as VE
 *   draws its selections) — the article markup is never wrapped.
 * - Desktop: cards in a sidebar aligned with their highlights. Mobile: gutter
 *   lightbulbs + a bottom sheet with "N of M" pagination.
 * - Publish runs the pre-save "Before publishing" step with checks only.
 */
import { computed, inject, nextTick, onBeforeUnmount, onMounted, reactive, ref, shallowRef, watch } from 'vue'
import { CdxButton, CdxCheckbox, CdxDialog, CdxIcon, CdxToast } from '@wikimedia/codex'
import {
  cdxIconAlert,
  cdxIconArrowDown,
  cdxIconArrowUp,
  cdxIconClose,
  cdxIconExpand,
  cdxIconLightbulb,
  cdxIconLightbulbDashed,
  cdxIconSuccess,
  cdxIconLightbulbOutline,
} from '@wikimedia/codex-icons'

import FindingBody from './FindingBody.vue'
import CitoidDialog, { type CitationInsert, type ExistingReference } from './CitoidDialog.vue'
import PublishDialog, { type DiffBlock } from './PublishDialog.vue'
import VeDialogs, { type VeDialogKind } from './VeDialogs.vue'
import { useConfig } from '@/composables/useConfig'
import { editorHasAtLeast25Edits, editorIsExperienced, editorShowsPublishPath } from '@/config'
import { useEffectiveEditorEditCount } from '@/composables/useEffectiveEditorEditCount'
import VeToolbar from './VeToolbar.vue'
import * as fix from './engine/actions'
import {
  createAddReferenceFinding,
  detectSuggestions,
  leadParagraphs,
  leadWordCount,
  prepare,
  sortFindings,
  type ChoiceAction,
  type Finding,
} from './engine/checks'
import { resolveRedirect } from './engine/api'
import { addTemplateChips, stripTemplateChips } from './engine/templateChips'
import {
  addReferenceChecks,
  categorizePaste,
  pasteFinding,
  recheckTone,
  toneCheckForBlock,
} from './engine/editChecks'
import { STR } from './engine/strings'
import { applySuggestionSettings, suggestionSettings } from './settings'
import welcomeGlobe from './assets/neutral-baby-globe.gif'
import {
  PROTOWIKI_EDIT_SUGGESTIONS_INDICATOR,
  editorCountKey,
  editorSuggestionCounts,
} from '@/components/article/shared/editSuggestionsIndicator'
import { contextualIcon } from './engine/suggestionIcons'

const props = defineProps<{
  html: string
  skin: 'desktop' | 'mobile'
  page: { title: string; lang: string; host: string }
  /** Opened from a section's edit link (`data-mw-section-id`). */
  section?: string | null
}>()

const { editCount, editCountReady } = useEffectiveEditorEditCount()

const emit = defineEmits<{
  /** Leave without publishing (edits are discarded). */
  exit: []
  /** Published: the edited article HTML. */
  published: [html: string]
  /** Suggestions on/off — the page layout widens for the sidebar on desktop. */
  sidebar: [open: boolean]
  /** Every suggestion found in the article (before the settings filter). */
  detected: [count: number]
}>()

const isMobile = computed(() => props.skin === 'mobile')

// ── Surface ──────────────────────────────────────────────────────────────────

const surfaceRef = ref<HTMLElement | null>(null)
const wrapRef = ref<HTMLElement | null>(null)
const hasChanges = ref(false)
const canRedo = ref(false)
const modifiedBlocks = new Set<Element>()
const addedParagraphs = new Set<Element>()
let originalBlocks = new WeakSet<Element>()

const BLOCK_SELECTOR = 'p, li, dd, dt, td, th, h1, h2, h3, h4, h5, h6, figcaption, pre'
/** Blocks compared for "Review your changes". */
const DIFF_BLOCKS = 'p, li, h2, h3, h4, h5, h6, figcaption'

function blockOf(node: Node | null): Element | null {
  const el = node ? (node.nodeType === 1 ? (node as Element) : node.parentElement) : null
  const block = el?.closest(BLOCK_SELECTOR) ?? null
  return block && surfaceRef.value?.contains(block) ? block : null
}

function cleanHtml(): string {
  const clone = surfaceRef.value!.cloneNode(true) as HTMLElement
  clone.querySelectorAll('[contenteditable]').forEach((el) => el.removeAttribute('contenteditable'))
  clone.querySelectorAll('.ve-review-focus').forEach((el) => el.classList.remove('ve-review-focus'))
  clone.querySelectorAll('.ve-section-hidden').forEach((el) => el.classList.remove('ve-section-hidden'))
  stripTemplateChips(clone)
  clone.querySelectorAll('.ve-caret-anchor').forEach((el) => el.remove())
  return clone.innerHTML
}

// ── Findings ─────────────────────────────────────────────────────────────────

type Status = 'pending' | 'done' | 'dismissed'

const suggestions = shallowRef<Finding[]>([])
const checks = shallowRef<Finding[]>([])
const status = reactive(new Map<string, Status>())
const detecting = ref(true)
const focusedId = ref<string | null>(null)
const hoverId = ref<string | null>(null)
const busyId = ref<string | null>(null)
/** Finding ids showing their success state (card or green highlight), until timeout. */
const successIds = reactive(new Set<string>())
const successTitles = reactive(new Map<string, string>())
/** The publish-path card (first completed suggestion, editors with ≤10 edits). */
const publishPathId = ref<string | null>(null)
let publishPathShown = false
/**
 * "No more suggestions": the article had suggestions and all of them were
 * completed or dismissed. Holds the last reviewed suggestion (Vector: the card
 * takes its place; Minerva: shown in the bottom sheet).
 */
const allReviewedId = ref<string | null>(null)
/**
 * Last suggestion completed: its success state shows with the panel still open
 * while the toolbar bulb turns empty; once the success state is gone, the panel closes.
 */
const finishingLast = ref(false)
const dismissingId = ref<string | null>(null)
/** Blocks whose tone check was declined — not re-flagged this session. */
const dismissedToneBlocks = new WeakSet<Element>()

const modeEnabled = computed(() => suggestionSettings.enabled)

function initialSuggestionsOn(): boolean {
  return suggestionSettings.enabled
}

/** Suggestions start on, on desktop and mobile, for every editor. */
const suggestionsOn = ref(initialSuggestionsOn())

function isLive(f: Finding): boolean {
  if (f.element && !f.element.isConnected) return false
  return f.ranges.some((r) => r.startContainer.isConnected && (!r.collapsed || !!f.element))
}

// ── Loading + section editing ────────────────────────────────────────────────

/** "Loading editor…" (Minerva) / progress bar + faded article (Vector). */
const loadingEditor = ref(true)
/** Minerva section editing: only this section is shown until "Edit full page". */
const sectionOnly = ref<string | null>(isMobile.value && props.section ? props.section : null)
/** Bumped when sections are shown/hidden, so scope-dependent lists recompute. */
const scopeVersion = ref(0)

function isHidden(node: Node): boolean {
  const el = node.nodeType === 1 ? (node as Element) : node.parentElement
  return !!el?.closest('.ve-section-hidden')
}

function inScope(f: Finding): boolean {
  void scopeVersion.value
  if (!sectionOnly.value) return true
  return !isHidden(f.element ?? f.ranges[0].startContainer)
}

function applySectionOnly(id: string) {
  const surface = surfaceRef.value!
  const target = surface.querySelector(`section[data-mw-section-id="${id}"]`)
  if (!target) {
    sectionOnly.value = null
    return
  }
  for (let el: Element = target; el !== surface && el.parentElement; el = el.parentElement) {
    for (const sibling of Array.from(el.parentElement.children)) {
      if (sibling !== el) sibling.classList.add('ve-section-hidden')
    }
  }
  scopeVersion.value++
}

/** "Edit full page": reveal the rest of the article, keeping the section where it is on screen. */
function editFullPage(direction: -1 | 1 = 1) {
  const surface = surfaceRef.value!
  const target = sectionOnly.value ? surface.querySelector(`section[data-mw-section-id="${sectionOnly.value}"]`) : null
  const before = target?.getBoundingClientRect().top ?? 0
  surface.querySelectorAll('.ve-section-hidden').forEach((el) => el.classList.remove('ve-section-hidden'))
  sectionOnly.value = null
  layoutMinHeight.value = undefined
  scopeVersion.value++
  nextTick(() => {
    if (target) window.scrollBy({ top: target.getBoundingClientRect().top - before })
    // Production nudges the page 130px towards the newly revealed content.
    window.scrollBy({ top: direction * 130, behavior: 'smooth' })
    scheduleLayout()
  })
}

function sectionElement(): Element | null {
  return sectionOnly.value
    ? (surfaceRef.value?.querySelector(`section[data-mw-section-id="${sectionOnly.value}"]`) ?? null)
    : null
}

/** "Edit full page" placement (`ArticleTarget`): top unless first, bottom unless last. */
const sectionEdges = computed(() => {
  void scopeVersion.value
  const target = sectionElement()
  const sections = Array.from(surfaceRef.value?.querySelectorAll('section[data-mw-section-id]') ?? []).filter(
    (s) => Number(s.getAttribute('data-mw-section-id')) >= 0,
  )
  if (!target) return { first: true, last: true }
  const index = sections.indexOf(target)
  const last = sections.slice(index + 1).every((s) => target.contains(s))
  return { first: index <= 0, last }
})

/** Suggestions above / below the edited section (lightbulb + dot on each button). */
const outOfScope = computed(() => {
  void scopeVersion.value
  const target = sectionElement()
  const result = { above: 0, below: 0 }
  if (!target) return result
  for (const f of filteredSuggestions.value) {
    if (status.get(f.id) !== 'pending' || !isLive(f) || inScope(f)) continue
    const node = f.element ?? f.ranges[0].startContainer
    if (target.compareDocumentPosition(node) & Node.DOCUMENT_POSITION_PRECEDING) result.above++
    else result.below++
  }
  return result
})

/**
 * Minerva section editing opens at the section heading, right under the
 * toolbar: the top "Edit full page" area is only revealed by scrolling up.
 * The layout gets enough height for that, however short the section is.
 */
const layoutRef = ref<HTMLElement | null>(null)
const layoutMinHeight = ref<string | undefined>(undefined)

function scrollPastTopButton() {
  const heading = sectionElement()?.querySelector(':scope > :is(h2, h3, h4, h5, h6)')
  const layout = layoutRef.value
  if (!heading || !layout) return
  const toolbar = 48
  const headingTop = heading.getBoundingClientRect().top + window.scrollY
  const layoutTop = layout.getBoundingClientRect().top + window.scrollY
  layoutMinHeight.value = `${headingTop - layoutTop + window.innerHeight}px`
  nextTick(() => window.scrollTo({ top: Math.max(0, headingTop - toolbar - 8) }))
}

/** Desktop: full page, scrolled so the section heading sits under the toolbar. */
function scrollToSection(id: string) {
  const heading = surfaceRef.value?.querySelector(`section[data-mw-section-id="${id}"] > :is(h2, h3, h4, h5, h6)`)
  if (!heading) return
  const toolbar = 42
  window.scrollTo({ top: Math.max(0, heading.getBoundingClientRect().top + window.scrollY - toolbar - 16) })
}

/** Suggestions after the settings filter (type + custom count). */
/** "Show stacked suggestions" (Mock settings): extra suggestion that stacks on an existing paragraph. */
const stackExtra = shallowRef<Finding | null>(null)
const filteredSuggestions = computed(() => {
  const list = applySuggestionSettings(suggestions.value)
  return stackExtra.value && suggestionSettings.showStacked ? sortFindings([...list, stackExtra.value]) : list
})

/**
 * With "Show stacked suggestions" on, make sure at least one paragraph has more
 * than one suggestion: if none does, add "Add a citation" to a paragraph that
 * already has another suggestion near its top (so the Minerva rail stacks them).
 */
function computeStackExtra() {
  stackExtra.value = null
  if (!suggestionSettings.showStacked) return
  const byBlock = new Map<Element, Finding[]>()
  for (const f of applySuggestionSettings(suggestions.value)) {
    const block = blockOf(f.element ?? f.ranges[0]?.startContainer ?? null)
    if (block) byBlock.set(block, [...(byBlock.get(block) ?? []), f])
  }
  if ([...byBlock.values()].some((list) => list.length > 1)) return
  const candidates = [...byBlock].filter(
    ([block, list]) =>
      block.tagName === 'P' && (block.textContent ?? '').trim().length >= 50 && !list.some((f) => f.type === 'addReference'),
  )
  const nearTop = ([block, list]: [Element, Finding[]]) =>
    Math.abs(list[0].ranges[0].getBoundingClientRect().top - block.getBoundingClientRect().top) < 16
  const pick = candidates.find(nearTop) ?? candidates[0]
  if (!pick) return
  const extra = createAddReferenceFinding(pick[0])
  status.set(extra.id, 'pending')
  stackExtra.value = extra
}

/** Every finding, including the extra "Show stacked suggestions" one. */
function allFindings(): Finding[] {
  return [...suggestions.value, ...(stackExtra.value && suggestionSettings.showStacked ? [stackExtra.value] : []), ...checks.value]
}

const pendingSuggestions = computed(() =>
  filteredSuggestions.value.filter((f) => status.get(f.id) === 'pending' && isLive(f) && inScope(f)),
)
const pendingChecks = computed(() =>
  checks.value.filter((f) => status.get(f.id) === 'pending' && isLive(f) && inScope(f)),
)

/** A check on the same range wins over a suggestion (`updateForListener`). */
function overlapsCheck(f: Finding): boolean {
  return pendingChecks.value.some((c) =>
    c.ranges.some((cr) =>
      f.ranges.some(
        (fr) =>
          cr.compareBoundaryPoints(Range.START_TO_END, fr) > 0 && cr.compareBoundaryPoints(Range.END_TO_START, fr) < 0,
      ),
    ),
  )
}

function byPosition(a: Finding, b: Finding): number {
  const r = a.ranges[0].compareBoundaryPoints(Range.START_TO_START, b.ranges[0])
  return r
}

/** What the sidebar / sheet lists (pending items plus transient success cards). */
const displayed = computed<Finding[]>(() => {
  if (review.value) return review.value.items.filter((f) => status.get(f.id) !== 'done' || successIds.has(f.id))
  const transient = allFindings().filter(
    (f) =>
      ((successIds.has(f.id) || publishPathId.value === f.id) && status.get(f.id) === 'done') ||
      (!isMobile.value && allReviewedId.value === f.id),
  )
  if (loadingEditor.value) return []
  const visibleSuggestions = suggestionsOn.value
    ? pendingSuggestions.value.filter((f) => !overlapsCheck(f))
    : []
  const list = [...pendingChecks.value, ...visibleSuggestions, ...(suggestionsOn.value ? transient : transient.filter((f) => f.mode === 'check'))].sort(byPosition)
  return isMobile.value ? longestFirstInStacks(list) : list
})

/** Length of a finding's highlighted text. */
function highlightLength(f: Finding): number {
  if (f.ranges?.length) return f.ranges.reduce((n, r) => n + r.toString().length, 0)
  return f.element?.textContent?.length ?? 0
}

/**
 * Minerva stacks: suggestions in the same paragraph share one rail icon. Within a
 * paragraph the one with the most highlighted text comes first (it opens first and
 * leads the pager); the paragraph keeps its place in the document order.
 */
function longestFirstInStacks(list: Finding[]): Finding[] {
  const groups: { block: Element | null; items: Finding[] }[] = []
  for (const f of list) {
    const block = blockOf(f.element ?? f.ranges[0]?.startContainer ?? null)
    const group = block ? groups.find((g) => g.block === block) : null
    if (group) group.items.push(f)
    else groups.push({ block, items: [f] })
  }
  return groups.flatMap((g) => (g.items.length > 1 ? [...g.items].sort((a, b) => highlightLength(b) - highlightLength(a)) : g.items))
}

const pendingDisplayed = computed(() => displayed.value.filter((f) => status.get(f.id) === 'pending'))

/** Toolbar badge: suggestions only (`editcheck-toolbar-suggestions-count`). */
const badgeCount = computed(() => pendingSuggestions.value.length)
/** Mobile: the grey rail track (and the room for it) only when there's a suggestion or check to show. */
const hasRailItems = computed(() => (suggestionsOn.value && (badgeCount.value > 0 || finishingLast.value)) || pendingChecks.value.length > 0)

async function runDetection() {
  if (!modeEnabled.value) {
    suggestions.value = []
    detecting.value = false
    emit('detected', 0)
    scheduleLayout()
    return
  }
  detecting.value = true
  const root = surfaceRef.value!
  const edits = editCount.value
  const findings = await detectSuggestions(root, props.page, {
    experiencedEditor: editorIsExperienced(edits),
    atLeast25Edits: editorHasAtLeast25Edits(edits),
  })
  for (const f of findings) status.set(f.id, 'pending')
  suggestions.value = findings
  computeStackExtra()
  detecting.value = false
  emit('detected', findings.length)
  scheduleLayout()
}

watch([editCount, editCountReady], () => {
  if (!editCountReady.value || loadingEditor.value || !surfaceRef.value) return
  void runDetection()
})

// ── Toasts ───────────────────────────────────────────────────────────────────

const toast = ref<{ id: number; text: string } | null>(null)
let toastTimer: ReturnType<typeof setTimeout> | null = null
let toastCounter = 0
function showToast(text: string, options: { duration?: number; immediate?: boolean } = {}) {
  if (toastTimer) clearTimeout(toastTimer)
  const show = () => {
    toast.value = { id: ++toastCounter, text }
    toastTimer = setTimeout(() => (toast.value = null), options.duration ?? 2000)
  }
  // Minerva shows the toggle toast 500 ms after the change.
  if (isMobile.value && !options.immediate) toastTimer = setTimeout(show, 500)
  else show()
}

/** Minerva "0 suggestions" empty state as a toast: gone after 4 seconds. */
function showEmptyToast() {
  showToast('There are no suggestions to improve this article for now.', { duration: 4000, immediate: true })
}

watch(
  () => suggestionSettings.enabled,
  (enabled) => {
    if (!enabled) {
      suggestionsOn.value = false
      suggestions.value = []
      checks.value = []
      review.value = null
      sheetOpen.value = false
      focusedId.value = null
      emit('sidebar', false)
      emit('detected', 0)
      scheduleLayout()
      return
    }
    suggestionsOn.value = initialSuggestionsOn()
    if (!editCountReady.value || loadingEditor.value || !surfaceRef.value) return
    void runDetection()
  },
)

/**
 * Desktop suggestions side panel: only while there are suggestions to show,
 * so with 0 suggestions the article stays centred whether the toggle is on or off.
 */
const sidebarWanted = computed(
  () =>
    modeEnabled.value &&
    !loadingEditor.value &&
    !isMobile.value &&
    suggestionsOn.value &&
    // "No more suggestions" card keeps the panel open until it is closed.
    (detecting.value || badgeCount.value > 0 || !!allReviewedId.value || finishingLast.value),
)
watch(sidebarWanted, (open) => emit('sidebar', open))
// Read mode uses the editor's real count once known: the indicator shows with at
// least 1 suggestion and hides only at 0. Whole article, not just the section being edited.
const articleSuggestionCount = computed(
  () => filteredSuggestions.value.filter((f) => status.get(f.id) === 'pending').length,
)
let leavingEditor = false
watch([articleSuggestionCount, detecting, loadingEditor], () => {
  // Never record while loading, detecting or closing (the surface is torn down then).
  if (leavingEditor || detecting.value || loadingEditor.value) return
  editorSuggestionCounts.set(editorCountKey(props.page.host, props.page.title), articleSuggestionCount.value)
})
onBeforeUnmount(() => {
  leavingEditor = true
})
watch(() => suggestionSettings.highlightStyle, () => scheduleLayout())
watch(
  () => [suggestionSettings.showStacked, suggestionSettings.limit, JSON.stringify(suggestionSettings.types)],
  () => {
    computeStackExtra()
    scheduleLayout()
  },
)

watch(suggestionsOn, (on) => {
  if (!modeEnabled.value) return
  if (!isMobile.value) suggestionSettings.rememberedToggle = on
  if (!on) {
    sheetOpen.value = false
    focusedId.value = null
  }
  // No "Suggestions turned on / off" toasts or card glow (removed from the prototypes).
  scheduleLayout()
})

// ── Highlight overlay ────────────────────────────────────────────────────────

interface Box {
  top: number
  left: number
  width: number
  height: number
}
const boxes = shallowRef(new Map<string, Box[]>())
const blockBars = shallowRef(new Map<string, Box>())

function rectsFor(f: Finding, origin: DOMRect): Box[] {
  const out: Box[] = []
  const add = (r: DOMRect) => {
    if (r.width < 1 || r.height < 1) return
    out.push({ top: r.top - origin.top, left: r.left - origin.left, width: r.width, height: r.height })
  }
  if (f.element && (f.element.tagName === 'FIGURE' || f.element.tagName === 'SUP')) {
    add(f.element.getBoundingClientRect())
    return out
  }
  for (const range of f.ranges.slice(0, 1)) for (const r of Array.from(range.getClientRects())) add(r)
  return out
}

function isBlockFinding(f: Finding): boolean {
  return (
    f.type === 'addReference' ||
    f.type === 'tone' ||
    f.type === 'headingLevel' ||
    f.type === 'textMatch-potential-LLM' ||
    f.type === 'imageCaption'
  )
}

function measure() {
  const wrap = wrapRef.value
  if (!wrap) return
  const origin = wrap.getBoundingClientRect()
  const next = new Map<string, Box[]>()
  const bars = new Map<string, Box>()
  for (const f of displayed.value) {
    let list = rectsFor(f, origin)
    // A completed suggestion whose text was removed or replaced (unlink, remove link…) has nothing
    // left to measure: keep its last boxes so the success highlight and rail check still show.
    if (!list.length && (successIds.has(f.id) || publishPathId.value === f.id)) list = boxes.value.get(f.id) ?? []
    next.set(f.id, list)
    // Rail on the left: block-level suggestions, and every edit check
    // ("Just rail" in Mock settings: every suggestion, as it is their only marker).
    if (list.length && (isBlockFinding(f) || f.mode === 'check' || suggestionSettings.highlightStyle === 'rail')) {
      const top = Math.min(...list.map((b) => b.top))
      const bottom = Math.max(...list.map((b) => b.top + b.height))
      bars.set(f.id, { top, left: 0, width: 2, height: bottom - top })
    }
  }
  boxes.value = next
  blockBars.value = bars
  measureVeil()
  nextTick(layoutCards)
}

// ── Minerva "Overlay when opening a suggestion" (Mock settings → Prominence…) ──
// A light backdrop covers everything except the block of the open suggestion / check,
// so that block is the only part left to edit. Tapping the backdrop closes the sheet.

const veilActive = computed(
  () =>
    isMobile.value &&
    !review.value &&
    suggestionSettings.sheetProminence === 'overlay' &&
    sheetOpen.value &&
    sheetMode.value === 'finding' &&
    !!sheetFinding.value,
)
/** The uncovered band (relative to the surface wrap): the selected block plus a little air. */
const veilBand = ref<{ top: number; bottom: number } | null>(null)
const VEIL_PADDING = 8

function measureVeil() {
  const f = veilActive.value ? sheetFinding.value : null
  const wrap = wrapRef.value
  const block = f ? blockOf(f.element ?? f.ranges[0]?.startContainer ?? null) : null
  if (!f || !wrap || !block) {
    veilBand.value = null
    return
  }
  const origin = wrap.getBoundingClientRect()
  const r = block.getBoundingClientRect()
  veilBand.value = { top: r.top - origin.top - VEIL_PADDING, bottom: r.bottom - origin.top + VEIL_PADDING }
}

let layoutTimer: ReturnType<typeof setTimeout> | undefined
function scheduleLayout() {
  clearTimeout(layoutTimer)
  layoutTimer = setTimeout(() => nextTick(measure), 16)
}

function highlightState(f: Finding): string {
  if (successIds.has(f.id) || (publishPathId.value === f.id && status.get(f.id) === 'done')) return 'success'
  if (focusedId.value === f.id && (!isMobile.value || sheetOpen.value)) return 'selected'
  if (hoverId.value === f.id && !isMobile.value) return 'hover'
  return 'default'
}

// ── Desktop sidebar layout (aligned to highlights, stacked without overlap) ──

const cardEls = new Map<string, HTMLElement>()
const cardTops = reactive(new Map<string, number>())
/** Before publishing: where the single card sits (heading above, pager below). */
const reviewBox = ref<{ top: number; height: number } | null>(null)
const sidebarHeight = ref(0)
const sidebarRef = ref<HTMLElement | null>(null)

function setCardEl(id: string, el: unknown) {
  if (el instanceof HTMLElement) cardEls.set(id, el)
  else cardEls.delete(id)
}

function desiredTop(f: Finding): number {
  const list = boxes.value.get(f.id)
  return list?.length ? Math.min(...list.map((b) => b.top)) : 0
}

/** Desktop cards that already have a position (others are hidden until laid out). */
const placedCardIds = reactive(new Set<string>())

function layoutCards() {
  if (isMobile.value) return
  const items = review.value ? displayed.value.filter((f) => f.id === currentReview.value?.id) : displayed.value
  let cursor = -Infinity
  // Keep the focused card next to its highlight: lay out from it in both directions.
  const focusIndex = items.findIndex((f) => f.id === focusedId.value)
  const tops = new Map<string, number>()
  const height = (f: Finding) => cardEls.get(f.id)?.offsetHeight ?? 44
  if (focusIndex >= 0) {
    const anchor = items[focusIndex]
    tops.set(anchor.id, desiredTop(anchor))
    let below = desiredTop(anchor) + height(anchor) + 8
    for (let i = focusIndex + 1; i < items.length; i++) {
      const top = Math.max(desiredTop(items[i]), below)
      tops.set(items[i].id, top)
      below = top + height(items[i]) + 8
    }
    let above = desiredTop(anchor) - 8
    for (let i = focusIndex - 1; i >= 0; i--) {
      const top = Math.min(desiredTop(items[i]), above - height(items[i]))
      tops.set(items[i].id, top)
      above = top - 8
    }
    // If stacking upward ran past the top, push everything down.
    const minTop = Math.min(...tops.values())
    if (minTop < 0) for (const [id, t] of tops) tops.set(id, t - minTop)
  } else {
    for (const f of items) {
      const top = Math.max(desiredTop(f), cursor)
      tops.set(f.id, top)
      cursor = top + height(f) + 8
    }
  }
  cardTops.clear()
  for (const [id, t] of tops) cardTops.set(id, t)
  // Cards that just appeared (suggestions toggled on, a new finding…) take their place without
  // sliding down from the top; the slide transition comes back on the next frame.
  for (const id of [...placedCardIds]) if (!tops.has(id)) placedCardIds.delete(id)
  const fresh = [...tops.keys()].filter((id) => !placedCardIds.has(id))
  if (fresh.length)
    nextTick(() => {
      // The new tops are in the DOM: commit them (reflow) before turning the transition back on.
      for (const id of fresh) void cardEls.get(id)?.offsetHeight
      for (const id of fresh) if (cardTops.has(id)) placedCardIds.add(id)
    })
  const reviewed = review.value ? items[0] : null
  if (reviewed) {
    // Card next to its highlight, with room for the heading above it.
    const top = Math.max(tops.get(reviewed.id) ?? 0, 52)
    cardTops.set(reviewed.id, top)
    reviewBox.value = { top, height: height(reviewed) }
  } else reviewBox.value = null
  sidebarHeight.value = Math.max(0, ...items.map((f) => (tops.get(f.id) ?? 0) + height(f)))
}

// ── "View suggestions" (desktop pill / mobile banner) ────────────────────────

const offscreenDirection = ref<'up' | 'down' | null>(null)
/** Desktop: the sidebar column in window coordinates, for the fixed "View suggestions". */
const pillColumn = ref<{ left: string; width: string }>({ left: '0px', width: '325px' })
const anyInView = ref(true)
const seenOnMobile = ref(false)
const bannerDismissed = ref(false)
/**
 * Discoverability: after Dismiss or Complete, "View suggestions" waits
 * PILL_DELAY_MS (after the success state, for Complete) instead of popping up.
 */
const PILL_DELAY_MS = 1000
const pillHeld = ref(false)
/** Welcome "View suggestions" / "Not now": no pill until a suggestion is completed or dismissed. */
const pillWaitsForAction = ref(false)
let pillHoldTimer: ReturnType<typeof setTimeout> | undefined
let pillHeldForPublishPath = false

function holdPill(ms: number) {
  if (!discoverability) return
  pillWaitsForAction.value = false
  clearTimeout(pillHoldTimer)
  pillHeldForPublishPath = false
  pillHeld.value = true
  pillHoldTimer = setTimeout(() => (pillHeld.value = false), ms)
}

function holdPillUntilPublishPathCloses() {
  if (!discoverability) return
  pillWaitsForAction.value = false
  clearTimeout(pillHoldTimer)
  pillHeld.value = true
  pillHeldForPublishPath = true
}

watch(publishPathId, (id) => {
  if (!id && pillHeldForPublishPath) holdPill(PILL_DELAY_MS)
})

/** First pending suggestion whose highlight is in the viewport (discoverability nudges). */
const firstVisibleId = ref<string | null>(null)
/** Every pending suggestion in the viewport, in document order. */
const visibleIds = ref<string[]>([])

function updateViewport() {
  const wrap = wrapRef.value
  if (!wrap) return
  const side = sidebarRef.value?.getBoundingClientRect()
  if (side) pillColumn.value = { left: `${side.left}px`, width: `${side.width}px` }
  const origin = wrap.getBoundingClientRect()
  const viewTop = isMobile.value ? 48 : 0
  const viewBottom = window.innerHeight - (isMobile.value && sheetOpen.value ? sheetHeight.value : 0)
  let nearestAbove = -Infinity
  let nearestBelow = Infinity
  let inView = false
  const visible: string[] = []
  for (const f of pendingDisplayed.value) {
    if (!boxes.value.get(f.id)?.length) continue
    const top = desiredTop(f) + origin.top
    if (top >= viewTop && top <= viewBottom) {
      inView = true
      visible.push(f.id)
    } else if (top < viewTop) nearestAbove = Math.max(nearestAbove, top)
    else nearestBelow = Math.min(nearestBelow, top)
  }
  firstVisibleId.value = visible[0] ?? null
  if (visible.join() !== visibleIds.value.join()) visibleIds.value = visible
  anyInView.value = inView
  if (inView && isMobile.value) seenOnMobile.value = true
  if (inView) offscreenDirection.value = null
  else if (viewTop - nearestAbove < nearestBelow - viewBottom) offscreenDirection.value = 'up'
  else if (nearestBelow !== Infinity) offscreenDirection.value = 'down'
  else offscreenDirection.value = nearestAbove !== -Infinity ? 'up' : null
}

/** Minerva "Proximity" (and "Proximity + other changes"): selected text sits 40px above the sheet. */
const proximityMode = computed(
  () => isMobile.value && (suggestionSettings.sheetProminence === 'proximity' || suggestionSettings.sheetProminence === 'proximityOnly'),
)
/** "Colored bottom sheet": also tinted sheet, small quiet rail buttons, line-by-line wipe. */
const proximityStyled = computed(() => isMobile.value && suggestionSettings.sheetProminence === 'proximity')
/**
 * "No highlighted text when unselected" (Minerva radio / desktop checkbox): unselected suggestions
 * have no highlight, unselected checks a faint one, and one-line highlights wipe in when selected.
 */
const quietHighlights = computed(() =>
  isMobile.value ? suggestionSettings.sheetProminence === 'proximityOnly' : suggestionSettings.desktopNoHighlight,
)
/** Gap between the selected text and the sheet: 32px, 40px for "Colored bottom sheet". */
const sheetGap = computed(() => (proximityStyled.value ? 40 : 32))

function scrollToFinding(f: Finding, block: ScrollLogicalPosition = 'center') {
  const el = f.element ?? f.ranges[0].startContainer.parentElement
  if (!el) return
  if (isMobile.value) {
    markAutoScroll()
    const rect = (f.element ?? f.ranges[0]).getBoundingClientRect()
    const usable = Math.max(160, window.innerHeight - (sheetHeight.value || 220))
    if (proximityMode.value) {
      // Sit the selected text as close to the sheet as possible; a block taller than the space left aligns to the top instead.
      const fromBottom = usable - sheetGap.value - rect.height
      const desired = fromBottom >= 72 ? fromBottom : 72
      smoothScrollTo(f, rect.top + window.scrollY - desired)
      return
    }
    const desired = Math.max(72, Math.min(usable * 0.36, usable - 96))
    window.scrollTo({ top: Math.max(0, rect.top + window.scrollY - desired), behavior: 'smooth' })
    return
  }
  const rect = (f.element ?? f.ranges[0]).getBoundingClientRect()
  const offset = block === 'center' ? window.innerHeight / 2 - rect.height / 2 : 80
  smoothScrollTo(f, rect.top + window.scrollY - offset)
}

/** Smooth-scroll to a finding and note where it lands, so its wipe can wait for the scroll. */
function smoothScrollTo(f: Finding, top: number) {
  const maxScroll = document.documentElement.scrollHeight - window.innerHeight
  const target = Math.round(Math.min(maxScroll, Math.max(0, top)))
  window.scrollTo({ top: target, behavior: 'smooth' })
  wipeScroll = { id: f.id, target }
  setTimeout(checkWipe, 0)
}

/** Section editing with nothing to suggest here, but suggestions in other sections. */
const onlyElsewhere = computed(
  () => !!sectionOnly.value && !pendingDisplayed.value.length && outOfScope.value.above + outOfScope.value.below > 0,
)

/** Arrow on the banner: towards the suggestions (for a section, where the others are). */
const bannerDirection = computed(() =>
  onlyElsewhere.value ? (outOfScope.value.below > 0 ? 'down' : 'up') : offscreenDirection.value,
)

/** From a section with no suggestions: open the full page and go to the nearest one. */
function viewSuggestionsElsewhere() {
  const target = sectionElement()
  const direction = outOfScope.value.below > 0 ? 1 : -1
  editFullPage(direction)
  setTimeout(() => {
    const items = pendingDisplayed.value
    if (!items.length) return
    const next =
      direction === 1
        ? items.find((f) => target && target.compareDocumentPosition(f.element ?? f.ranges[0].startContainer) & Node.DOCUMENT_POSITION_FOLLOWING)
        : [...items].reverse().find((f) => target && target.compareDocumentPosition(f.element ?? f.ranges[0].startContainer) & Node.DOCUMENT_POSITION_PRECEDING)
    const f = next ?? items[0]
    scrollToFinding(f)
    setTimeout(() => focus(f), 600)
  }, 300)
}

/** Production: scroll to the nearest action, preferring the one above. */
function viewSuggestions() {
  if (onlyElsewhere.value) {
    viewSuggestionsElsewhere()
    return
  }
  const wrap = wrapRef.value
  if (!wrap) return
  const origin = wrap.getBoundingClientRect()
  const items = pendingDisplayed.value.filter((f) => boxes.value.get(f.id)?.length)
  if (!items.length) return
  const viewTop = isMobile.value ? 48 : 0
  const viewBottom = window.innerHeight
  const top = (f: Finding) => desiredTop(f) + origin.top
  const visible = items.find((f) => top(f) >= viewTop && top(f) <= viewBottom)
  if (visible) {
    focus(visible)
    return
  }
  const above = items.filter((f) => top(f) < viewTop)
  const below = items.filter((f) => top(f) > viewBottom)
  const target =
    offscreenDirection.value === 'up' ? (above[above.length - 1] ?? below[0]) : (below[0] ?? above[above.length - 1])
  if (!target) return
  scrollToFinding(target)
  setTimeout(() => focus(target), isMobile.value ? 600 : 400)
}

// ── Focus / selection sync ───────────────────────────────────────────────────

function focus(f: Finding | null) {
  if (publishPathId.value && f?.id !== publishPathId.value) publishPathId.value = null
  focusedId.value = f?.id ?? null
  if (f && isMobile.value) openSheet(f)
  nextTick(layoutCards)
}

function findingAtPoint(x: number, y: number, target: EventTarget | null): Finding | undefined {
  const el = target as Element | null
  const byElement = pendingDisplayed.value.find((f) => f.element && el && (f.element === el || f.element.contains(el)) && (f.element.tagName === 'FIGURE' || f.element.tagName === 'SUP'))
  if (byElement) return byElement
  const origin = wrapRef.value!.getBoundingClientRect()
  const px = x - origin.left
  const py = y - origin.top
  const hits = pendingDisplayed.value.filter((f) =>
    (boxes.value.get(f.id) ?? []).some((b) => px >= b.left && px <= b.left + b.width && py >= b.top && py <= b.top + b.height),
  )
  // Smallest highlight wins (a link inside a paragraph-wide citation suggestion).
  return hits.sort((a, b) => area(a) - area(b))[0]
}
function area(f: Finding): number {
  return (boxes.value.get(f.id) ?? []).reduce((sum, b) => sum + b.width * b.height, 0)
}

function onSurfaceClick(e: MouseEvent) {
  if (review.value) return
  const hit = findingAtPoint(e.clientX, e.clientY, e.target)
  if ((e.target as Element).closest('a')) e.preventDefault()
  if (hit) {
    // With the overlay on, the open suggestion's text is where you edit: tapping it keeps the sheet.
    if (isMobile.value && sheetOpen.value && focusedId.value === hit.id) {
      if (!veilActive.value) closeSheet()
    } else focus(hit)
  }
}

let hoverFrame = 0
function onSurfaceMove(e: MouseEvent) {
  if (isMobile.value) return
  cancelAnimationFrame(hoverFrame)
  hoverFrame = requestAnimationFrame(() => {
    hoverId.value = findingAtPoint(e.clientX, e.clientY, e.target)?.id ?? null
  })
}

// ── Editing: input, paste, tone on leaving a paragraph ──────────────────────

let lastBlock: Element | null = null
const pageInfo = computed(() => ({ lang: props.page.lang, title: props.page.title }))

function onInput() {
  restartIdle()
  hasChanges.value = true
  canRedo.value = false
  const block = blockOf(window.getSelection()?.anchorNode ?? null)
  if (block) {
    modifiedBlocks.add(block)
    if (block.tagName === 'P' && !originalBlocks.has(block)) addedParagraphs.add(block)
    // Edits inside a tone check's paragraph make it stale — "Recheck" instead of "Revise".
    for (const c of pendingChecks.value) {
      if (c.type === 'tone' && c.data?.block === block && !c.revising) {
        c.revising = true
        checks.value = [...checks.value]
      }
    }
  }
  scheduleLayout()
}

async function runToneCheck(block: Element) {
  if (!modeEnabled.value) return
  if (!block.isConnected || dismissedToneBlocks.has(block)) return
  if (checks.value.some((c) => c.type === 'tone' && c.data?.block === block && status.get(c.id) === 'pending')) return
  const finding = await toneCheckForBlock(block, pageInfo.value)
  if (!finding) return
  status.set(finding.id, 'pending')
  checks.value = [...checks.value, finding]
  scheduleLayout()
}

/** addReference mid-edit only shows while suggestions are visible (`onBranchNodeChange`). */
function runAddReferenceMidEdit() {
  if (!modeEnabled.value || !suggestionsOn.value) return
  const found = addReferenceChecks(surfaceRef.value!, addedParagraphs).filter(
    (f) => !checks.value.some((c) => c.type === 'addReference' && c.data?.paragraph === f.data?.paragraph),
  )
  for (const f of found) status.set(f.id, 'pending')
  if (found.length) {
    checks.value = [...checks.value, ...found]
    scheduleLayout()
  }
}

function onSelectionChange() {
  const sel = window.getSelection()
  if (!sel?.anchorNode || !surfaceRef.value?.contains(sel.anchorNode)) return
  const block = blockOf(sel.anchorNode)
  if (lastBlock && block !== lastBlock && modifiedBlocks.has(lastBlock)) {
    const left = lastBlock
    modifiedBlocks.delete(left)
    void runToneCheck(left)
    runAddReferenceMidEdit()
  }
  lastBlock = block
  // Moving the cursor into an action's range focuses it (desktop).
  if (!isMobile.value && sel.isCollapsed && !review.value) {
    const range = sel.getRangeAt(0)
    const hit = pendingDisplayed.value.find((f) =>
      f.ranges.some((r) => r.isPointInRange(range.startContainer, range.startOffset)) && !isBlockFinding(f),
    )
    if (hit && hit.id !== focusedId.value) focus(hit)
  }
}

function onKeydown(e: KeyboardEvent) {
  // The original prototype also checks tone when pressing Enter in an edited paragraph.
  if (e.key === 'Enter') {
    const block = blockOf(window.getSelection()?.anchorNode ?? null)
    if (block && modifiedBlocks.has(block)) {
      modifiedBlocks.delete(block)
      setTimeout(() => {
        void runToneCheck(block)
        runAddReferenceMidEdit()
      }, 0)
    }
  }
}

function onPaste(e: ClipboardEvent) {
  const data = e.clipboardData
  if (!data) return
  e.preventDefault()
  const categories = categorizePaste(data)
  const text = data.getData('text/plain').replace(/\r?\n+/g, ' ')
  if (!text) return
  const sel = window.getSelection()
  if (!sel?.rangeCount) return
  document.execCommand('insertText', false, text)
  const after = sel.getRangeAt(0)
  const node = after.startContainer
  const range = document.createRange()
  if (node.nodeType === 3 && after.startOffset >= text.length) {
    range.setStart(node, after.startOffset - text.length)
    range.setEnd(node, after.startOffset)
  } else {
    range.setStart(node, 0)
    range.setEnd(after.startContainer, after.startOffset)
  }
  if (!modeEnabled.value) return
  const finding = pasteFinding(range, categories)
  if (!finding) return
  status.set(finding.id, 'pending')
  checks.value = [...checks.value, finding]
  // takesFocus: the paste check opens itself.
  nextTick(() => {
    scheduleLayout()
    focus(finding)
  })
}

function onCopy(e: ClipboardEvent) {
  // Mark copies from the article as internal (VE → VE pastes aren't checked).
  const sel = window.getSelection()
  if (!sel || sel.isCollapsed) return
  e.clipboardData?.setData('text/plain', sel.toString())
  e.clipboardData?.setData('application/x-protowiki-ve', '1')
  e.preventDefault()
}

function undo() {
  document.execCommand('undo')
  canRedo.value = true
  scheduleLayout()
}
function redo() {
  document.execCommand('redo')
  scheduleLayout()
}
function textStyle(command: string) {
  document.execCommand(command)
  hasChanges.value = true
}

// ── Acting on a card ─────────────────────────────────────────────────────────

const dialog = ref<{
  kind: VeDialogKind
  finding: Finding
  initial?: string
  fields?: { key: string; label: string }[]
} | null>(null)

/** Suggestions completed in this session (for "No more suggestions"). */
const completedSuggestionCount = computed(
  () => filteredSuggestions.value.filter((f) => status.get(f.id) === 'done').length,
)
const allReviewedText = computed(() => {
  const n = completedSuggestionCount.value
  if (n === 0) return 'You’ve reviewed all suggestions in this article. You can continue editing.'
  return `You’ve reviewed all suggestions in this article. You can now publish your ${n} ${n === 1 ? 'suggestion' : 'suggestions'} completed or continue editing.`
})

/** After completing / dismissing a suggestion: was it the last one? Then show "No more suggestions". */
/** Was this the article's last suggestion to review? */
function isLastReviewed(f: Finding): boolean {
  if (f.mode !== 'suggestion' || review.value) return false
  return filteredSuggestions.value.length > 0 && pendingSuggestions.value.length === 0
}

function showAllReviewedIfDone(f: Finding): boolean {
  if (!isLastReviewed(f)) return false
  return showAllReviewed(f)
}

function showAllReviewed(f: Finding): boolean {
  // "Empty state when completed/declined all suggestions" (Mock settings): nothing, card or toast.
  // The toolbar lightbulb animates from filled to empty in every case.
  if (suggestionSettings.allReviewedState !== 'card') {
    if (focusedId.value === f.id) focusedId.value = null
    if (isMobile.value) closeSheet()
    if (suggestionSettings.allReviewedState === 'toast') showToast('No more suggestions', { duration: 4000, immediate: true })
    scheduleLayout()
    return true
  }
  allReviewedId.value = f.id
  if (focusedId.value === f.id) focusedId.value = null
  if (isMobile.value) {
    // The last suggestion's sheet closes, then the empty state opens in the sheet.
    closeSheet()
    setTimeout(() => {
      if (allReviewedId.value !== f.id) return
      sheetMode.value = 'allReviewed'
      sheetEntering.value = true
      sheetOpen.value = true
      nextTick(() => requestAnimationFrame(() => (sheetEntering.value = false)))
    }, 500)
  }
  scheduleLayout()
  return true
}

function closeAllReviewed() {
  allReviewedId.value = null
  if (isMobile.value) closeSheet()
  scheduleLayout()
}

// A suggestion is pending again (settings changed…): drop the empty state.
watch(
  () => pendingSuggestions.value.length,
  (n) => {
    if (n > 0 && allReviewedId.value) closeAllReviewed()
  },
)

function complete(f: Finding, message?: string) {
  status.set(f.id, 'done')
  hasChanges.value = true
  if (review.value) {
    scheduleLayout()
    return
  }
  if (focusedId.value === f.id) focusedId.value = null
  const isSuggestion = f.mode === 'suggestion'
  if (isLastReviewed(f)) {
    successTitles.set(f.id, message ?? STR.successSuggestion)
    successIds.add(f.id)
    finishingLast.value = true
    holdPill(2000 + PILL_DELAY_MS)
    if (isMobile.value) closeSheet()
    setTimeout(() => {
      successIds.delete(f.id)
      finishingLast.value = false
      showAllReviewed(f)
      scheduleLayout()
    }, 2000)
    scheduleLayout()
    return
  }
  if (isSuggestion && !publishPathShown && (guided.value || editorShowsPublishPath(editCount.value))) {
    // `showPublishPath`: once, for the first completed suggestion.
    publishPathShown = true
    publishPathId.value = f.id
    holdPillUntilPublishPathCloses()
    if (isMobile.value) {
      closeSheet()
      setTimeout(() => openPublishPathSheet(f), 500)
    }
  } else {
    successTitles.set(f.id, message ?? (isSuggestion ? STR.successSuggestion : STR.successCheck))
    successIds.add(f.id)
    holdPill(2000 + PILL_DELAY_MS)
    setTimeout(() => {
      successIds.delete(f.id)
      scheduleLayout()
    }, 2000)
    if (isMobile.value) closeSheet()
  }
  scheduleLayout()
}

function dismiss(f: Finding) {
  if (f.type === 'tone' && f.data?.block) dismissedToneBlocks.add(f.data.block)
  holdPill(isMobile.value && !review.value ? 250 + PILL_DELAY_MS : PILL_DELAY_MS)
  if (isMobile.value && !review.value) {
    dismissingId.value = f.id
    setTimeout(() => {
      dismissingId.value = null
      status.set(f.id, 'dismissed')
      if (showAllReviewedIfDone(f)) return
      closeSheet()
      scheduleLayout()
    }, 250)
    return
  }
  if (review.value) {
    status.set(f.id, 'dismissed')
    if (focusedId.value === f.id) focusedId.value = null
    scheduleLayout()
    return
  }
  // Vector: the card fades out while sliding off to the right, then it's removed.
  dismissingId.value = f.id
  setTimeout(() => {
    dismissingId.value = null
    status.set(f.id, 'dismissed')
    if (focusedId.value === f.id) focusedId.value = null
    if (showAllReviewedIfDone(f)) return
    scheduleLayout()
  }, 100)
}

/** Scroll to a suggestion and open it (desktop card / mobile sheet). */
function openSuggestion(f: Finding) {
  scrollToFinding(f)
  setTimeout(() => focus(f), isMobile.value ? 600 : 400)
}

async function act(f: Finding, action: ChoiceAction, reason?: string) {
  void reason
  const root = surfaceRef.value!
  if (review.value) return reviewAct(f, action)
  switch (action) {
    case 'dismiss':
    case 'reject':
      return dismiss(f)
    case 'keep':
      return complete(f, f.type === 'llm-paste' ? 'Thank you for sharing your reason to keep the pasted text!' : 'Thank you for sharing your reason to keep the pasted text!')
    case 'accept':
      if (f.type === 'suggestedLink') {
        fix.addInternalLink(f.ranges[0], f.data!.target)
        return complete(f)
      }
      openCitoid(f)
      return
    case 'add':
      openCitoid(f, { replace: true })
      return
    case 'convert':
      openCitoid(f, { replace: true, query: f.data?.href })
      return
    case 'edit':
      if (f.type === 'disambiguation') {
        dialog.value = { kind: 'link', finding: f, initial: f.data?.title }
        return
      }
      if (f.type === 'imageCaption') {
        dialog.value = { kind: 'caption', finding: f }
        return
      }
      if (f.type === 'requiredTemplateParam') {
        dialog.value = {
          kind: 'template',
          finding: f,
          fields: (f.data!.missing as { template: string; name: string; partIndex: number }[]).map((m) => ({
            key: `${m.partIndex}:${m.name}`,
            label: `${m.template.replace(/^Template:/, '')}: ${m.name}`,
          })),
        }
        return
      }
      if (f.type === 'tone' || f.type === 'leadLength') {
        // Revise: tag as revising and put the cursor at the end of the paragraph (or lead).
        f.revising = true
        if (f.mode === 'check') checks.value = [...checks.value]
        else suggestions.value = [...suggestions.value]
        const range = document.createRange()
        const end = f.type === 'leadLength' ? (f.data!.paragraphs as Element[]).at(-1)! : f.data!.block
        range.selectNodeContents(end)
        range.collapse(false)
        const sel = window.getSelection()
        sel?.removeAllRanges()
        sel?.addRange(range)
        surfaceRef.value?.focus()
        if (isMobile.value) closeSheet()
      }
      return
    case 'recheck': {
      busyId.value = f.id
      const started = Date.now()
      if (f.type === 'leadLength') {
        // Recheck: still over 400 words?
        const d = prepare(surfaceRef.value!, props.page)
        const words = leadWordCount(d, leadParagraphs(d))
        await new Promise((r) => setTimeout(r, Math.max(0, 500 - (Date.now() - started))))
        busyId.value = null
        f.revising = false
        suggestions.value = [...suggestions.value]
        if (words <= 400) complete(f, 'Thank you for considering the length of the lead section!')
        return
      }
      const stillFlagged = await Promise.race([
        recheckTone(f.data!.block, pageInfo.value),
        new Promise<boolean>((resolve) => setTimeout(() => resolve(true), 3000)),
      ])
      await new Promise((r) => setTimeout(r, Math.max(0, 500 - (Date.now() - started))))
      busyId.value = null
      if (!stillFlagged) complete(f, 'Thank you for considering tone!')
      return
    }
    case 'remove':
      if (f.type === 'paste' || f.type === 'llm-paste') fix.removeRanges(f.ranges)
      else if (f.type === 'doubleBold') fix.removeBold(f.element!)
      else fix.removeLink(f.element!)
      return complete(f)
    case 'merge':
      fix.mergeLinks(f.data!.links)
      return complete(f)
    case 'fix':
      if (f.type === 'fakeHeading') {
        const paragraph = f.data!.paragraph as Element
        fix.paragraphToHeading(paragraph, Math.max(fix.precedingHeadingLevel(paragraph) ?? 3, 3))
        return complete(f)
      }
      if (f.type === 'redirect') {
        // "Update link": point at the redirect's target; the link text stays.
        busyId.value = f.id
        const to = await resolveRedirect(props.page.host, f.data!.title)
        busyId.value = null
        if (!to) return
        fix.relink(f.element!, to)
        return complete(f)
      }
      fix.setHeadingLevel(f.data!.heading, f.data!.targetLevel)
      return complete(f)
    case 'valid':
      return complete(f)
    case 'invalid':
      return dismiss(f)
    case 'delete':
      fix.deleteRange(f.ranges[0])
      return complete(f)
    case 'useTarget':
      fix.fixYearLink(f, 'target')
      return complete(f)
    case 'useLabel':
      fix.fixYearLink(f, 'label')
      return complete(f)
  }
  void root
}

function onDialogSubmit(value: string) {
  const d = dialog.value
  dialog.value = null
  if (!d) return
  const root = surfaceRef.value!
  const f = d.finding
  if (d.kind === 'citation') {
    if (f.type === 'citationNeeded') fix.replaceWithCitation(root, f.element!, value)
    else if (f.type === 'convertReference') {
      /* Citoid replaces the bare reference with a formatted one: the marker stays. */
    } else fix.addCitationToParagraph(root, f.data!.paragraph, value)
  } else if (d.kind === 'link') {
    fix.relink(f.element!, value)
  } else if (d.kind === 'caption') {
    fix.setImageCaption(f.element!, value)
  } else if (d.kind === 'template') {
    fix.setTemplateParams(f.element!, JSON.parse(value), f.data!.missing)
  }
  if (review.value) {
    reviewResolved(f)
    return
  }
  complete(f)
}

// ── Mobile sheet ─────────────────────────────────────────────────────────────

const sheetOpen = ref(false)
const sheetRef = ref<HTMLElement | null>(null)
const sheetHeight = ref(0)
const sheetMode = ref<'finding' | 'publishPath' | 'allReviewed'>('finding')
const sheetEntering = ref(false)
let sheetObserver: ResizeObserver | null = null
watch(sheetRef, (el) => {
  sheetObserver?.disconnect()
  sheetObserver = null
  if (!el) return
  sheetObserver = new ResizeObserver(() => (sheetHeight.value = el.offsetHeight))
  sheetObserver.observe(el)
})
onBeforeUnmount(() => sheetObserver?.disconnect())
const rollDirection = ref<'next' | 'prev' | null>(null)

const sheetFinding = computed(() =>
  allFindings().find((f) => f.id === (sheetMode.value === 'publishPath' ? publishPathId.value : focusedId.value)) ?? null,
)

function openSheet(f: Finding) {
  sheetMode.value = 'finding'
  focusedId.value = f.id
  sheetOpen.value = true
  nextTick(() => {
    sheetHeight.value = sheetRef.value?.offsetHeight ?? 0
    const rect = (f.element ?? f.ranges[0]).getBoundingClientRect()
    const sheetTop = window.innerHeight - sheetHeight.value
    if (proximityMode.value || !(rect.top >= 56 && rect.bottom <= sheetTop - 16)) scrollToFinding(f)
  })
}

function openPublishPathSheet(f: Finding) {
  sheetMode.value = 'publishPath'
  publishPathId.value = f.id
  sheetEntering.value = true
  sheetOpen.value = true
  nextTick(() => requestAnimationFrame(() => (sheetEntering.value = false)))
}

/**
 * Mobile: when the selected suggestion's highlighted text scrolls out of view, the sheet's
 * type icon becomes an arrow (up or down), and icon + title scroll back to it.
 */
const sheetTargetDirection = ref<'up' | 'down' | null>(null)
/** Our own scroll to a finding is under way; the arrow waits until it ends. */
let autoScrollUntil = 0

function updateSheetTargetDirection() {
  const f = isMobile.value && sheetOpen.value && sheetMode.value === 'finding' && !review.value ? sheetFinding.value : null
  if (!f || Date.now() < autoScrollUntil) {
    sheetTargetDirection.value = null
    return
  }
  const rect = (f.element ?? f.ranges[0]).getBoundingClientRect()
  const viewTop = 48
  const viewBottom = window.innerHeight - (sheetHeight.value || 0)
  sheetTargetDirection.value = rect.bottom <= viewTop ? 'up' : rect.top >= viewBottom ? 'down' : null
}

function markAutoScroll() {
  autoScrollUntil = Date.now() + 900
  sheetTargetDirection.value = null
  setTimeout(updateSheetTargetDirection, 950)
}

watch([sheetFinding, sheetOpen, sheetMode], () => nextTick(updateSheetTargetDirection))

function onSheetGoBack() {
  if (sheetTargetDirection.value && sheetFinding.value) scrollToFinding(sheetFinding.value)
}

function closeSheet() {
  sheetOpen.value = false
  if (sheetMode.value === 'publishPath') publishPathId.value = null
  if (sheetMode.value === 'allReviewed') allReviewedId.value = null
  sheetMode.value = 'finding'
  if (!review.value) focusedId.value = null
}

const pagerItems = computed(() => (review.value ? review.value.items.filter((f) => status.get(f.id) === 'pending') : pendingDisplayed.value))
const pagerIndex = computed(() => Math.max(0, pagerItems.value.findIndex((f) => f.id === focusedId.value)))

function goTo(delta: 1 | -1) {
  const next = pagerItems.value[pagerIndex.value + delta]
  if (!next) return
  rollDirection.value = delta === 1 ? 'next' : 'prev'
  setTimeout(() => (rollDirection.value = null), 300)
  if (review.value) {
    review.value.index = review.value.items.indexOf(next)
    focusedId.value = next.id
    scrollToFinding(next)
    nextTick(layoutCards)
    return
  }
  if (isMobile.value) openSheet(next)
  else focus(next)
  scrollToFinding(next)
}

/** Publish-path card "View more": go to the adjacent action. */
function viewMore() {
  const current = allFindings().find((f) => f.id === publishPathId.value)
  publishPathId.value = null
  sheetMode.value = 'finding'
  const items = pendingDisplayed.value
  const next = current ? items.find((f) => byPosition(f, current) > 0) ?? items[0] : items[0]
  if (!next) {
    closeSheet()
    return
  }
  scrollToFinding(next)
  focus(next)
}

// Mobile gutter lightbulbs (one per highlight row; overlapping rows share one).
const gutterMarks = computed(() => {
  if (!isMobile.value) return []
  const marks: {
    top: number
    /** Bottom of the rail: the highlighted lines, or the whole paragraph when suggestions stack. */
    bottom: number
    ids: string[]
    state: 'pending' | 'success' | 'check'
    experimental: boolean
    type: string
    block: Element | null
  }[] = []
  for (const f of displayed.value) {
    const list = boxes.value.get(f.id)
    if (!list?.length) continue
    const top = Math.min(...list.map((b) => b.top))
    const bottom = Math.max(...list.map((b) => b.top + b.height))
    const completed = successIds.has(f.id) || (publishPathId.value === f.id && status.get(f.id) === 'done')
    const state = completed ? 'success' : f.mode === 'check' ? 'check' : 'pending'
    // Stacked: suggestions in the same block (paragraph) share one rail icon with a count.
    const block = blockOf(f.element ?? f.ranges[0]?.startContainer ?? null)
    const existing = marks.find((m) => (block && m.block === block) || Math.abs(m.top - top) < 20)
    if (existing) {
      existing.top = Math.min(existing.top, top)
      existing.bottom = Math.max(existing.bottom, bottom)
      existing.ids.push(f.id)
      // A just-completed suggestion shows its success check even when it shares the icon.
      if (state === 'success') existing.state = 'success'
      else if (state === 'check' && existing.state !== 'success') existing.state = 'check'
      existing.experimental = existing.experimental && !!f.experimental
    } else marks.push({ top, bottom, ids: [f.id], state, experimental: !!f.experimental, type: f.type, block })
  }
  // Several suggestions in one paragraph: the rail spans the whole paragraph (as in production).
  const origin = wrapRef.value?.getBoundingClientRect()
  for (const m of marks) {
    if (m.ids.length < 2 || !m.block || !origin) continue
    const r = m.block.getBoundingClientRect()
    m.top = Math.min(m.top, r.top - origin.top)
    m.bottom = Math.max(m.bottom, r.bottom - origin.top)
  }
  return marks
})

/**
 * The suggestion a rail icon stands for: the open one when it belongs to this mark,
 * otherwise the first (longest) one — so a stacked icon matches the open sheet.
 */
function markLead(mark: { ids: string[] }): Finding | null {
  const id = sheetOpen.value && focusedId.value && mark.ids.includes(focusedId.value) ? focusedId.value : mark.ids[0]
  return displayed.value.find((d) => d.id === id) ?? null
}
/** Rail icon: alert for checks, else the lead suggestion's icon (a mixed stack follows the open finding). */
function markIcon(mark: { ids: string[]; type: string; state: string; experimental: boolean }) {
  const lead = markLead(mark)
  const open = !!lead && sheetOpen.value && lead.id === focusedId.value
  const isCheck = open ? lead!.mode === 'check' : mark.state === 'check'
  if (isCheck) return cdxIconAlert
  return lead ? suggestionIcon(lead.type, !!lead.experimental) : suggestionIcon(mark.type, mark.experimental)
}
/** "Contextual icons V2" badge for a rail icon (follows the open finding, like the icon). */
function markBadge(mark: { ids: string[]; type: string; state: string }) {
  // Stacked marks show the count badge in that corner instead.
  if (mark.ids.length > 1 || mark.state === 'success' || markIcon(mark) === cdxIconAlert) return null
  const lead = markLead(mark)
  return lead ? badgeIcon(lead.type, lead.mode) : badgeIcon(mark.type, mark.state)
}

function openMark(ids: string[]) {
  const f = displayed.value.find((d) => d.id === ids[0])
  if (!f) return
  if (sheetOpen.value && focusedId.value === f.id) closeSheet()
  else focus(f)
}

// ── Pre-save: Before publishing ──────────────────────────────────────────────

const review = ref<{ items: Finding[]; index: number } | null>(null)
const currentReview = computed(() => {
  if (!review.value) return null
  const pending = review.value.items.filter((f) => status.get(f.id) === 'pending')
  return pending.find((f) => f.id === focusedId.value) ?? pending[0] ?? null
})
const reviewBlocks = computed(() => {
  const set = new Set<Element>()
  for (const f of review.value?.items ?? []) {
    const block = f.data?.paragraph ?? f.data?.block
    if (block) set.add(block)
  }
  return set
})
const publishing = ref(false)

watch(reviewBlocks, (blocks, old) => {
  old?.forEach((b) => b.classList.remove('ve-review-focus'))
  blocks.forEach((b) => b.classList.add('ve-review-focus'))
})

async function publish() {
  if (publishing.value) return
  if (!modeEnabled.value) {
    finishPublish()
    return
  }
  publishing.value = true
  const root = surfaceRef.value!
  // onBeforeSave, without suggestions: addReference on new paragraphs, tone on edited ones.
  const items: Finding[] = addReferenceChecks(root, addedParagraphs).filter(
    (f) => !checks.value.some((c) => c.type === 'addReference' && c.data?.paragraph === f.data?.paragraph && status.get(c.id) === 'dismissed'),
  )
  const toneBlocks = new Set<Element>()
  for (const c of checks.value) if (c.type === 'tone' && status.get(c.id) === 'pending') toneBlocks.add(c.data!.block)
  for (const b of modifiedBlocks) toneBlocks.add(b)
  for (const block of toneBlocks) {
    if (!block.isConnected || dismissedToneBlocks.has(block)) continue
    const tone = await toneCheckForBlock(block, pageInfo.value)
    if (tone) items.push(tone)
  }
  publishing.value = false
  if (!items.length) {
    finishPublish()
    return
  }
  items.sort(byPosition)
  for (const f of items) status.set(f.id, 'pending')
  review.value = { items, index: 0 }
  sheetOpen.value = isMobile.value
  sheetMode.value = 'finding'
  focusedId.value = items[0].id
  scrollToFinding(items[0])
  scheduleLayout()
}

function reviewAct(f: Finding, action: ChoiceAction) {
  if (action === 'dismiss' || action === 'reject') {
    if (f.type === 'tone' && f.data?.block) dismissedToneBlocks.add(f.data.block)
    status.set(f.id, 'dismissed')
    return reviewAdvance(true)
  }
  if (action === 'accept') {
    openCitoid(f)
    return
  }
  if (action === 'edit' && f.type === 'tone') {
    // "Revise" leaves pre-save and goes back to editing that paragraph.
    review.value = null
    sheetOpen.value = false
    const existing = checks.value.find((c) => c.type === 'tone' && c.data?.block === f.data?.block)
    if (!existing) {
      checks.value = [...checks.value, f]
    }
    status.set((existing ?? f).id, 'pending')
    focusedId.value = null
    void act(existing ?? f, 'edit')
    scheduleLayout()
    return
  }
}

function reviewResolved(f: Finding) {
  status.set(f.id, 'done')
  hasChanges.value = true
  setTimeout(() => reviewAdvance(false), 500)
}

function reviewAdvance(rejected: boolean) {
  if (!review.value) return
  const pending = review.value.items.filter((f) => status.get(f.id) === 'pending')
  if (pending.length) {
    focusedId.value = pending[0].id
    scrollToFinding(pending[0])
    scheduleLayout()
    return
  }
  // Last one resolved: continue to save (2 s on desktop so the change can be seen).
  setTimeout(finishPublish, !isMobile.value && !rejected ? 2000 : 0)
}

function leaveReview() {
  review.value = null
  sheetOpen.value = false
  focusedId.value = null
  scheduleLayout()
}

// ── Save dialog ──────────────────────────────────────────────────────────────

const { user } = useConfig()
const saveOpen = ref(false)
const saveDiff = ref<DiffBlock[]>([])
/** Text of every block when the editor opened, for "Review your changes". */
const originalTexts = new Map<Element, string>()

function blockText(el: Element): string {
  const clone = el.cloneNode(true) as Element
  clone.querySelectorAll('[data-ve-ui], style').forEach((n) => n.remove())
  return (clone.textContent ?? '').replace(/\s+/g, ' ').trim()
}

function computeDiff(): DiffBlock[] {
  const out: DiffBlock[] = []
  const surface = surfaceRef.value!
  for (const [el, before] of originalTexts) {
    if (!el.isConnected) {
      if (before) out.push({ before, after: '' })
      continue
    }
    const after = blockText(el)
    if (after !== before) out.push({ before, after })
  }
  surface.querySelectorAll(DIFF_BLOCKS).forEach((el) => {
    if (!originalTexts.has(el) && !el.closest('[contenteditable="false"]')) {
      const after = blockText(el)
      if (after) out.push({ before: '', after })
    }
  })
  return out
}

/** "Publish changes": after the pre-save checks, the save dialog. */
function finishPublish() {
  review.value = null
  saveDiff.value = computeDiff()
  saveOpen.value = true
}

function onSaved() {
  saveOpen.value = false
  emit('published', cleanHtml())
}

// ── Citoid ───────────────────────────────────────────────────────────────────

const citoid = ref<{ finding: Finding; anchor: HTMLElement | null; replace: boolean; query?: string } | null>(null)
let caretAnchor: HTMLElement | null = null

function openCitoid(f: Finding, options: { replace?: boolean; query?: string } = {}) {
  let anchor: HTMLElement | null = (f.element as HTMLElement | undefined) ?? null
  if (!anchor && f.data?.paragraph) {
    // Production collapses the cursor to the paragraph end and opens Citoid there.
    caretAnchor = document.createElement('span')
    caretAnchor.className = 've-caret-anchor'
    caretAnchor.setAttribute('data-ve-ui', '')
    caretAnchor.setAttribute('contenteditable', 'false')
    ;(f.data.paragraph as Element).appendChild(caretAnchor)
    anchor = caretAnchor
  }
  if (isMobile.value) closeSheet()
  citoid.value = { finding: f, anchor, replace: !!options.replace, query: options.query }
}

function closeCitoid() {
  caretAnchor?.remove()
  caretAnchor = null
  citoid.value = null
}

const existingReferences = computed<ExistingReference[]>(() => {
  void citoid.value
  const list: ExistingReference[] = []
  surfaceRef.value?.querySelectorAll('ol.mw-references > li').forEach((li, i) => {
    const text = li.querySelector('.mw-reference-text')
    if (!text) return
    list.push({ label: `[${i + 1}]`, html: text.innerHTML })
  })
  return list
})

function onCitationInsert(value: CitationInsert) {
  const c = citoid.value
  if (!c) return
  const root = surfaceRef.value!
  const f = c.finding
  closeCitoid()
  if (f.type === 'citationNeeded') fix.replaceWithCitation(root, f.element!, value.html, value.reuseLabel)
  else if (f.type === 'convertReference') fix.setReferenceBody(f.element!, value.html)
  else fix.addCitationToParagraph(root, f.data!.paragraph, value.html, value.reuseLabel)
  if (review.value) {
    reviewResolved(f)
    return
  }
  complete(f)
}

// ── Lifecycle ────────────────────────────────────────────────────────────────

let resizeObserver: ResizeObserver | null = null

function onScroll() {
  updateViewport()
  restartIdle()
  updateSheetTargetDirection()
}

onMounted(async () => {
  const surface = surfaceRef.value!
  const minimumLoad = new Promise((resolve) => setTimeout(resolve, isMobile.value ? 1200 : 1000))
  surface.innerHTML = props.html
  // Chips need layout (they mark templates that render nothing), so before hiding sections.
  addTemplateChips(surface)
  if (sectionOnly.value) applySectionOnly(sectionOnly.value)
  // Media, references and templates are edited through dialogs, not typed into.
  surface
    .querySelectorAll('figure, sup.mw-ref, [typeof~="mw:Transclusion"], table.infobox, .navbox, .reflist, ol.mw-references, style')
    .forEach((el) => el.setAttribute('contenteditable', 'false'))
  originalBlocks = new WeakSet(Array.from(surface.querySelectorAll(BLOCK_SELECTOR)))
  surface.querySelectorAll(DIFF_BLOCKS).forEach((el) => {
    if (!el.closest('[contenteditable="false"]')) originalTexts.set(el, blockText(el))
  })
  try {
    document.execCommand('defaultParagraphSeparator', false, 'p')
  } catch {
    /* unsupported */
  }
  document.addEventListener('selectionchange', onSelectionChange)
  window.addEventListener('scroll', onScroll, { passive: true })
  window.addEventListener('resize', scheduleLayout)
  resizeObserver = new ResizeObserver(() => scheduleLayout())
  resizeObserver.observe(surface)
  const detection = runDetection()
  if (discoverability && isMobile.value) await discoverabilityLoading(detection)
  // Vector: stay in the loading state until suggestions are found, so the editor
  // opens with them (no empty outline lightbulb while they load).
  else if (!isMobile.value) await Promise.all([minimumLoad, detection])
  else await minimumLoad
  loadingEditor.value = false
  if (!isMobile.value && props.section) nextTick(() => scrollToSection(props.section!))
  if (sectionOnly.value) nextTick(scrollPastTopButton)
  scheduleLayout()
  await detection
  updateViewport()
  if (discoverability) nextTick(startDiscoverability)
})

onBeforeUnmount(() => {
  document.removeEventListener('selectionchange', onSelectionChange)
  window.removeEventListener('scroll', onScroll)
  window.removeEventListener('resize', scheduleLayout)
  resizeObserver?.disconnect()
  clearTimeout(layoutTimer)
  clearTimeout(idleTimer)
  clearInterval(cardBounceTimer)
  clearTimeout(pillHoldTimer)
})

watch(displayed, () => scheduleLayout())
watch([focusedId, () => successIds.size, publishPathId], () => nextTick(layoutCards))
watch([veilActive, focusedId], () => nextTick(measureVeil))

// ── Minerva "Proximity": the selected highlight wipes in left to right once the scroll ends ──
const wipe = ref<{ id: string; phase: 'pending' | 'run' } | null>(null)
/** The last scroll to a finding (set by smoothScrollTo). */
let wipeScroll: { id: string; target: number } | null = null
let cancelWipeWait: (() => void) | null = null

/** Start the wipe once the page has reached the finding (or right away if it didn't scroll). */
function checkWipe(event?: Event) {
  const w = wipe.value
  if (!w || w.phase !== 'pending' || wipeScroll?.id !== w.id) return
  if (Math.abs(window.scrollY - wipeScroll.target) < 2 || event?.type === 'scrollend') runWipe()
}
function runWipe() {
  cancelWipeWait?.()
  if (wipe.value?.phase === 'pending') wipe.value = { id: wipe.value.id, phase: 'run' }
}

/**
 * Line-by-line wipe: each line starts once the one above is mostly drawn (the ease-out curve
 * fills ~85% in its first third), so the highlight flows from the top down. Pieces of the same
 * line (around links…) start in turn from left to right. Long paragraphs squeeze the step so
 * the whole wipe stays around a second.
 */
const WIPE_STEP = 120
const WIPE_MAX_STAGGER = 800
const wipeDelays = computed<number[]>(() => {
  const list = wipe.value ? boxes.value.get(wipe.value.id) ?? [] : []
  if (list.length < 2) return list.map(() => 0)
  // Group the boxes into visual lines by their vertical centre.
  const centres = [...new Set(list.map((b) => Math.round(b.top + b.height / 2)))].sort((a, b) => a - b)
  const lines: number[] = []
  for (const c of centres) if (!lines.length || c - lines[lines.length - 1] > 4) lines.push(c)
  const lineOf = (b: Box) => {
    const c = b.top + b.height / 2
    return lines.reduce((best, l, i) => (Math.abs(l - c) < Math.abs(lines[best] - c) ? i : best), 0)
  }
  const step = lines.length > 1 ? Math.min(WIPE_STEP, WIPE_MAX_STAGGER / (lines.length - 1)) : WIPE_STEP
  return list.map((b) => {
    const line = lineOf(b)
    const same = list.filter((o) => lineOf(o) === line)
    const left = Math.min(...same.map((o) => o.left))
    const right = Math.max(...same.map((o) => o.left + o.width))
    const along = right > left ? (b.left - left) / (right - left) : 0
    return Math.round(line * step + along * step)
  })
})

/**
 * "No highlighted text when unselected": only one-line highlights wipe in (suggestions and checks).
 * Decided from the live boxes, so a check measured after it was selected is still caught.
 */
const wipeOn = computed(() => {
  if (!wipe.value) return false
  return !(quietHighlights.value && !proximityStyled.value && lineCount(wipe.value.id) > 1)
})

/** Visual lines a finding's highlight spans. */
function lineCount(id: string) {
  const list = boxes.value.get(id) ?? []
  const centres = [...new Set(list.map((b) => Math.round(b.top + b.height / 2)))].sort((a, b) => a - b)
  let lines = 0
  let last = -Infinity
  for (const c of centres) if (c - last > 4) (lines++, (last = c))
  return lines
}

function armWipe(id: string) {
  cancelWipeWait?.()
  wipe.value = { id, phase: 'pending' }
  let scrolled = false
  const onScroll = (e: Event) => {
    scrolled = true
    checkWipe(e)
  }
  // No scroll under way shortly after selecting: nothing to wait for.
  const idle = setTimeout(() => !scrolled && runWipe(), 150)
  const cap = setTimeout(runWipe, 1500)
  window.addEventListener('scroll', onScroll, { passive: true })
  window.addEventListener('scrollend', checkWipe)
  setTimeout(checkWipe, 0)
  cancelWipeWait = () => {
    clearTimeout(idle)
    clearTimeout(cap)
    window.removeEventListener('scroll', onScroll)
    window.removeEventListener('scrollend', checkWipe)
    cancelWipeWait = null
  }
}

watch(
  () => {
    if (!focusedId.value) return null
    if (review.value) return quietHighlights.value ? focusedId.value : null
    if (isMobile.value)
      return (proximityStyled.value || quietHighlights.value) && sheetOpen.value && sheetMode.value === 'finding' ? focusedId.value : null
    return quietHighlights.value ? focusedId.value : null
  },
  (id) => {
    if (id) armWipe(id)
    else {
      cancelWipeWait?.()
      wipe.value = null
    }
  },
)
onBeforeUnmount(() => cancelWipeWait?.())
watch(boxes, () => updateViewport())

// ── Suggestions discoverability ──────────────────────────────────────────────
//
// Only where an `ArticleLive` opts in (`suggestions-indicator`). Two flows,
// from "First time using suggestion mode" (read when the editor opens):
// - first time: welcome dialog → "View suggestions" (opens the first one) /
//   "Not now" (no nudges) / X (pulse the first visible
//   suggestion, or bounce "View suggestions" when none is visible);
// - next times: no dialog; after a few idle seconds (no scrolling or typing)
//   the first visible suggestion or "View suggestions" bounces, and leaving
//   without changes asks "Before you go".
// Desktop has no gutter lightbulbs: its first visible card bounces instead.

const discoverability = !!inject(PROTOWIKI_EDIT_SUGGESTIONS_INDICATOR, null)
const firstTime = suggestionSettings.firstTime
const IDLE_MS = 3000

/** Minerva loading messages: 1 "Loading editor…", 2 "Looking for suggestions…", 3 "N found", 4 fade out. */
const loadingPhase = ref(0)
const loadingFound = ref(0)
const welcomeOpen = ref(false)
const welcomeCount = ref(0)
const beforeYouGoOpen = ref(false)
/** "Don't show this again": saved when the dialog closes, however it closes. */
const beforeYouGoDontShow = ref(false)
function saveBeforeYouGoChoice() {
  if (beforeYouGoDontShow.value) suggestionSettings.hideBeforeYouGo = true
}
watch(beforeYouGoOpen, (open) => {
  if (!open) saveBeforeYouGoChoice()
})
/** Came in through the welcome's "View suggestions": publish prompt on the first completion. */
const guided = ref(false)
/** 'pulse': first-time nudge (always on). 'idle': next-times nudge after IDLE_MS. */
const nudgeMode = ref<'pulse' | 'idle' | null>(null)
const idle = ref(false)
let idleTimer: ReturnType<typeof setTimeout> | undefined

const wait = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms))

async function discoverabilityLoading(detection: Promise<void>) {
  loadingPhase.value = 1
  await wait(1200)
  loadingPhase.value = 2
  await Promise.all([detection, wait(1000)])
  // No "N suggestions found" step: straight from "Looking for suggestions…" to fading out.
  loadingPhase.value = 4
  await wait(300)
  loadingPhase.value = 0
}

function startDiscoverability() {
  if (!pendingSuggestions.value.length) return
  if (firstTime) {
    welcomeCount.value = pendingSuggestions.value.length
    welcomeOpen.value = true
    return
  }
  nudgeMode.value = 'idle'
  restartIdle()
}

function restartIdle() {
  clearTimeout(idleTimer)
  idle.value = false
  if (nudgeMode.value !== 'idle') return
  idleTimer = setTimeout(() => (idle.value = true), IDLE_MS)
}

/** Opening any suggestion ends the nudges. */
watch(focusedId, (id) => {
  if (!id || !nudgeMode.value) return
  nudgeMode.value = null
  clearTimeout(idleTimer)
  idle.value = false
})

const nudging = computed(
  () =>
    !!nudgeMode.value &&
    (nudgeMode.value === 'pulse' || idle.value) &&
    !focusedId.value &&
    !sheetOpen.value &&
    !review.value &&
    suggestionsOn.value,
)
const pulseMarkId = computed(() => (nudging.value && nudgeMode.value === 'pulse' && isMobile.value ? firstVisibleId.value : null))
const bounceMarkId = computed(() => (nudging.value && nudgeMode.value === 'idle' && isMobile.value ? firstVisibleId.value : null))
/**
 * Desktop cards. First time: the bounce goes through the visible cards in
 * order, one bounce each (first, second, third… and round again).
 * Next times: the first visible card.
 */
const cardBounceStep = ref(0)
const cardBounceSequence = computed(() => nudging.value && nudgeMode.value === 'pulse' && !isMobile.value)
let cardBounceTimer: ReturnType<typeof setInterval> | undefined
watch(cardBounceSequence, (on) => {
  clearInterval(cardBounceTimer)
  cardBounceStep.value = 0
  if (on) cardBounceTimer = setInterval(() => cardBounceStep.value++, 2000)
})
watch(visibleIds, () => (cardBounceStep.value = 0))
const bounceCardId = computed(() => {
  if (!nudging.value || isMobile.value) return null
  if (!cardBounceSequence.value) return firstVisibleId.value
  const ids = visibleIds.value
  return ids.length ? ids[cardBounceStep.value % ids.length] : null
})
const pillBouncing = computed(() => nudging.value && !firstVisibleId.value)

function openFirstSuggestion() {
  const first = pendingDisplayed.value.find((f) => f.mode === 'suggestion')
  if (first) openSuggestion(first)
}

/** Welcome dialog buttons close it themselves; any other close is the X. */
let welcomeChoice = false
function welcomeViewSuggestions() {
  welcomeChoice = true
  welcomeOpen.value = false
  pillWaitsForAction.value = true
  guided.value = true
  openFirstSuggestion()
}
function welcomeNotNow() {
  welcomeChoice = true
  welcomeOpen.value = false
  pillWaitsForAction.value = true
}
function onWelcomeOpen(open: boolean) {
  welcomeOpen.value = open
  if (open || welcomeChoice) return
  nudgeMode.value = 'pulse'
}

function beforeYouGoViewSuggestions() {
  saveBeforeYouGoChoice()
  beforeYouGoOpen.value = false
  openFirstSuggestion()
}
function beforeYouGoLeave() {
  // Saved here: leaving unmounts the editor before the watcher would run.
  saveBeforeYouGoChoice()
  beforeYouGoOpen.value = false
  emit('exit')
}

// ── Leaving the editor ───────────────────────────────────────────────────────

/** "Are you sure?" (`visualeditor-viewpage-savewarning`) when leaving with changes. */
const leaveOpen = ref(false)

function requestExit() {
  if (hasChanges.value) leaveOpen.value = true
  else if (discoverability && !firstTime && !suggestionSettings.hideBeforeYouGo && pendingSuggestions.value.length) {
    beforeYouGoDontShow.value = false
    beforeYouGoOpen.value = true
  }
  else emit('exit')
}

function discardEdits() {
  leaveOpen.value = false
  emit('exit')
}

// Exposed for the page (Read / Edit tabs).
defineExpose({ hasChanges, requestExit })

/** Card icon: alert for checks, dashed lightbulb for experimental suggestions. */
/** Suggestion icon: the lightbulb, or a contextual icon per category (Mock settings → Other settings). */
function suggestionIcon(type: string, experimental: boolean) {
  if (suggestionSettings.suggestionIcons === 'contextual') {
    const icon = contextualIcon(type)
    if (icon) return icon
  }
  return experimental ? cdxIconLightbulbDashed : cdxIconLightbulb
}
const iconFor = (f: Finding) => (f.mode === 'check' ? cdxIconAlert : suggestionIcon(f.type, !!f.experimental))
/** "Contextual icons V2": the contextual icon as a badge on the lightbulb (suggestions only). */
function badgeIcon(type: string, mode: string) {
  if (mode === 'check' || suggestionSettings.suggestionIcons !== 'contextualBadge') return null
  return contextualIcon(type) ?? null
}

/** "Contextual icons V1 → With lightbulb indicator" (suggestions only). */
const showIndicator = (f: Finding) =>
  f.mode !== 'check' && suggestionSettings.suggestionIcons === 'contextual' && suggestionSettings.lightbulbIndicator

const subheadingFor = (f: Finding) =>
  f.experimental ? (f.mode === 'check' ? 'Experimental edit check for testing' : 'Experimental suggestion for testing') : null

const titleFor = (f: Finding) =>
  successIds.has(f.id) ? successTitles.get(f.id) ?? STR.successSuggestion : f.title
</script>

<template>
  <div
    class="ve-editor"
    :data-skin="skin"
    :class="{
      've-editor--suggestions': suggestionsOn,
      've-editor--rail': hasRailItems,
      've-editor--hl-rail': suggestionSettings.highlightStyle === 'rail',
      've-editor--review': !!review,
      've-editor--sheet-open': sheetOpen,
      've-editor--veil': veilActive,
      've-editor--proximity': proximityStyled,
      've-editor--near': proximityStyled,
      've-editor--quiet': quietHighlights,
      've-editor--loading': loadingEditor,
    }"
  >
    <VeToolbar
      v-model:suggestions-on="suggestionsOn"
      :show-suggestions-toggle="modeEnabled"
      :skin="skin"
      :count="badgeCount"
      :can-undo="hasChanges"
      :can-redo="canRedo"
      :can-publish="hasChanges && !publishing"
      :review="!!review"
      :loading="loadingEditor"
      :loading-phase="loadingPhase"
      :loading-found="loadingFound"
      @undo="undo"
      @redo="redo"
      @close="requestExit"
      @publish="publish"
      @back="leaveReview"
      @text-style="textStyle"
      @empty-toast="showEmptyToast"
    />

    <!-- Vector: the tagline sits under the editor toolbar. -->
    <p v-if="!isMobile" class="ve-editor__tagline">From Wikipedia, the free encyclopedia</p>

    <div ref="layoutRef" class="ve-editor__layout" :style="{ minHeight: sectionOnly ? layoutMinHeight : undefined }">
      <div v-if="sectionOnly && !loadingEditor && !sectionEdges.first" class="ve-full-page ve-full-page--top">
        <div class="ve-full-page__skeleton" aria-hidden="true"><div /><div /><div /><div /></div>
        <CdxButton class="ve-full-page__btn" @click="editFullPage(-1)">
          <span>Edit full page</span>
          <span
            v-if="suggestionsOn && outOfScope.above > 0"
            class="ve-full-page__indicator"
            :aria-label="`${outOfScope.above} suggestions above`"
          >
            <CdxIcon :icon="cdxIconLightbulb" />
          </span>
        </CdxButton>
      </div>
      <div ref="wrapRef" class="ve-editor__surface-wrap">
        <!-- Highlights (VE draws selections as overlays; the markup stays untouched) -->
        <div class="ve-editor__highlights" aria-hidden="true">
          <template v-for="f in displayed" :key="f.id">
            <div
              v-for="(b, i) in allReviewedId === f.id ? [] : boxes.get(f.id) ?? []"
              :key="i"
              class="ve-hl"
              :class="[
                `ve-hl--${highlightState(f)}`,
                `ve-hl--${f.mode}`,
                {
                  've-hl--wipe-pending': wipeOn && wipe?.id === f.id && wipe.phase === 'pending',
                  've-hl--wipe': wipeOn && wipe?.id === f.id && wipe.phase === 'run',
                },
              ]"
              :style="{
                top: `${b.top}px`,
                left: `${b.left}px`,
                width: `${b.width}px`,
                height: `${b.height}px`,
                '--ve-wipe-delay': wipe?.id === f.id ? `${wipeDelays[i] ?? 0}ms` : undefined,
              }"
            />
            <div
              v-if="!isMobile && allReviewedId !== f.id && blockBars.get(f.id)"
              class="ve-hl-bar"
              :class="[`ve-hl-bar--${highlightState(f)}`, `ve-hl-bar--${f.mode}`]"
              :style="{ top: `${blockBars.get(f.id)!.top}px`, height: `${blockBars.get(f.id)!.height}px` }"
            />
          </template>
        </div>

        <!-- eslint-disable-next-line vuejs-accessibility/no-static-element-interactions -->
        <div
          ref="surfaceRef"
          class="mw-parser-output ve-editor__surface"
          :class="{ 've-editor__surface--review': !!review }"
          contenteditable="true"
          spellcheck="true"
          role="textbox"
          aria-multiline="true"
          :aria-label="`Editing ${page.title}`"
          @input="onInput"
          @paste="onPaste"
          @copy="onCopy"
          @keydown="onKeydown"
          @click="onSurfaceClick"
          @mousemove="onSurfaceMove"
          @mouseleave="hoverId = null"
        />

        <!-- Mobile gutter -->
        <div v-if="isMobile && ((suggestionsOn && (detecting || badgeCount > 0 || finishingLast)) || pendingChecks.length)" class="ve-gutter" aria-hidden="false">
          <component
            :is="proximityStyled ? CdxButton : 'button'"
            v-for="mark in gutterMarks"
            :key="mark.ids.join()"
            type="button"
            v-bind="proximityStyled ? { weight: 'quiet', size: 'small' } : {}"
            class="ve-gutter__mark"
            :class="[
              `ve-gutter__mark--${mark.state}`,
              {
                've-gutter__mark--selected': sheetOpen && !!focusedId && mark.ids.includes(focusedId),
                've-gutter__mark--pulse': !!pulseMarkId && mark.ids.includes(pulseMarkId),
                've-gutter__mark--bounce': !!bounceMarkId && mark.ids.includes(bounceMarkId),
              },
            ]"
            :style="{ top: `${mark.top}px`, '--ve-rail-height': `${Math.max(20, mark.bottom - mark.top)}px` }"
            :aria-label="mark.state === 'check' ? 'Show check' : 'Show suggestion'"
            @mousedown.prevent
            @click.stop="openMark(mark.ids)"
          >
            <svg v-if="mark.state === 'success'" width="20" height="20" viewBox="0 0 20 20" aria-hidden="true">
              <path d="M10 1a9 9 0 110 18 9 9 0 010-18" fill="var(--color-success, #14866d)" />
              <path class="ve-success-check" d="M5.5 11.2 L8.5 13.5 L14.5 6.5" fill="none" stroke="white" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" />
            </svg>
            <CdxIcon
              v-else
              :icon="markIcon(mark)"
              :size="proximityStyled ? 'small' : 'medium'"
            />
            <CdxIcon
              v-if="markBadge(mark)"
              class="ve-icon-badge"
              size="x-small"
              :icon="markBadge(mark)!"
            />
            <span v-if="mark.ids.length > 1 && mark.state !== 'success'" class="ve-gutter__count">{{ mark.ids.length }}</span>
          </component>
        </div>

        <!-- Minerva overlay: covers all but the open suggestion's block; a tap closes the sheet. -->
        <Transition name="ve-veil">
          <div
            v-if="veilActive && veilBand"
            class="ve-veil ve-veil--above"
            :style="{ height: `calc(100vh + ${Math.max(0, veilBand.top)}px)` }"
            aria-hidden="true"
            @mousedown.prevent
            @click="closeSheet"
          />
        </Transition>
        <Transition name="ve-veil">
          <div
            v-if="veilActive && veilBand"
            class="ve-veil ve-veil--below"
            :style="{ top: `${veilBand.bottom}px` }"
            aria-hidden="true"
            @mousedown.prevent
            @click="closeSheet"
          />
        </Transition>
      </div>

      <div v-if="sectionOnly && !loadingEditor && !sectionEdges.last" class="ve-full-page ve-full-page--bottom">
        <div class="ve-full-page__skeleton" aria-hidden="true"><div /><div /><div /><div /></div>
        <CdxButton class="ve-full-page__btn" @click="editFullPage(1)">
          <span>Edit full page</span>
          <span
            v-if="suggestionsOn && outOfScope.below > 0"
            class="ve-full-page__indicator"
            :aria-label="`${outOfScope.below} suggestions below`"
          >
            <CdxIcon :icon="cdxIconLightbulb" />
          </span>
        </CdxButton>
      </div>

      <!-- Desktop sidebar -->
      <aside
        v-if="!isMobile && !loadingEditor && (suggestionsOn || pendingChecks.length || review)"
        ref="sidebarRef"
        class="ve-sidebar"
        :style="{ minHeight: `${sidebarHeight}px` }"
        :aria-label="review ? STR.reviewChanges : 'Suggestions'"
      >
        <!-- Before publishing: "Review changes" heading above the card, "N of M" below it -->
        <template v-if="review && reviewBox">
          <div class="ve-review-heading" :style="{ top: `${reviewBox.top - 52}px` }">
            {{ STR.reviewChanges }}
          </div>
          <div class="ve-review-pager" :style="{ top: `${reviewBox.top + reviewBox.height + 8}px` }">
            <span>{{ STR.nOfM(pagerIndex + 1, pagerItems.length) }}</span>
            <CdxButton weight="quiet" aria-label="prev" :disabled="pagerIndex <= 0" @click="goTo(-1)">
              <CdxIcon class="ve-icon-flip" :icon="cdxIconExpand" />
            </CdxButton>
            <CdxButton weight="quiet" aria-label="next" :disabled="pagerIndex >= pagerItems.length - 1" @click="goTo(1)">
              <CdxIcon :icon="cdxIconExpand" />
            </CdxButton>
          </div>
        </template>
        <template v-for="f in review ? (currentReview ? [currentReview] : []) : displayed" :key="f.id">
          <div
            :ref="(el) => setCardEl(f.id, el)"
            class="ve-card"
            :class="{
              've-card--expanded':
                focusedId === f.id || publishPathId === f.id || allReviewedId === f.id || successIds.has(f.id) || !!review,
              've-card--hover': hoverId === f.id,
              've-card--check': f.mode === 'check',
              've-card--success': successIds.has(f.id) || publishPathId === f.id || allReviewedId === f.id,
              've-card--bounce': bounceCardId === f.id,
              've-card--dismiss': dismissingId === f.id,
              've-card--unplaced': !placedCardIds.has(f.id),
            }"
            :style="{ top: `${cardTops.get(f.id) ?? 0}px` }"
            @mouseenter="hoverId = f.id"
            @mouseleave="hoverId = null"
          >
            <!-- No more suggestions (all reviewed) -->
            <template v-if="allReviewedId === f.id">
              <div class="ve-card__header ve-card__header--static">
                <span class="ve-card__icon ve-card__icon--subtle"><CdxIcon :icon="cdxIconLightbulbOutline" /></span>
                <span class="ve-card__title ve-card__title--bold">No more suggestions</span>
                <button type="button" class="ve-card__close" aria-label="Close" @click="closeAllReviewed">
                  <CdxIcon :icon="cdxIconClose" />
                </button>
              </div>
              <div class="ve-card__content">
                <p class="ve-card__text">{{ allReviewedText }}</p>
                <div class="ve-card__actions">
                  <CdxButton @click="closeAllReviewed">Continue editing</CdxButton>
                  <CdxButton v-if="completedSuggestionCount" action="progressive" @click="closeAllReviewed(); publish()">
                    {{ STR.publish }}
                  </CdxButton>
                </div>
              </div>
            </template>

            <!-- Publish path -->
            <template v-else-if="publishPathId === f.id">
              <div class="ve-card__header ve-card__header--static">
                <span class="ve-card__icon ve-card__icon--success"><CdxIcon :icon="cdxIconSuccess" /></span>
                <span class="ve-card__title">{{ STR.successSuggestion }}</span>
              </div>
              <div class="ve-card__content">
                <p class="ve-card__text">
                  Your change is ready to go live on Wikipedia. You can publish this change now or look for more to improve.
                </p>
                <div class="ve-card__actions">
                  <CdxButton v-if="pendingSuggestions.length" @click="viewMore">View more</CdxButton>
                  <CdxButton action="progressive" @click="publishPathId = null; publish()">{{ STR.publish }}</CdxButton>
                </div>
              </div>
            </template>

            <!-- Success (system message, auto-dismissed) -->
            <div v-else-if="successIds.has(f.id)" class="ve-card__header ve-card__header--static">
              <span class="ve-card__icon ve-card__icon--success">
                <svg width="20" height="20" viewBox="0 0 20 20" aria-hidden="true">
                  <path d="M10 1a9 9 0 110 18 9 9 0 010-18" fill="var(--color-success, #14866d)" />
                  <path class="ve-success-check" d="M5.5 11.2 L8.5 13.5 L14.5 6.5" fill="none" stroke="white" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" />
                </svg>
              </span>
              <span class="ve-card__title">{{ titleFor(f) }}</span>
            </div>

            <template v-else>
              <button
                type="button"
                class="ve-card__header"
                :aria-expanded="focusedId === f.id || !!review"
                @click="review ? null : focusedId === f.id ? focus(null) : focus(f)"
              >
                <span class="ve-card__icon">
                  <CdxIcon :icon="iconFor(f)" />
                  <CdxIcon v-if="badgeIcon(f.type, f.mode)" class="ve-icon-badge" size="x-small" :icon="badgeIcon(f.type, f.mode)!" />
                </span>
                <span class="ve-card__heading">
                  <span class="ve-card__title">{{ f.title }}</span>
                  <span v-if="subheadingFor(f) && (focusedId === f.id || review)" class="ve-card__subheading">
                    {{ subheadingFor(f) }}
                  </span>
                </span>
              </button>
              <div v-if="focusedId === f.id || review" class="ve-card__content">
                <FindingBody :finding="f" skin="desktop" :indicator="showIndicator(f)" :busy="busyId === f.id" @act="(a, r) => act(f, a, r)" />
              </div>
            </template>
          </div>
        </template>

        <!-- View suggestions -->
        <div
          v-if="!review && suggestionsOn && !anyInView && offscreenDirection && pendingDisplayed.length && !bannerDismissed && !welcomeOpen && !beforeYouGoOpen && !pillHeld && !pillWaitsForAction"
          class="ve-view-pill-wrap"
          :class="{ 've-view-pill-wrap--up': offscreenDirection === 'up' }"
          :style="pillColumn"
        >
          <div class="ve-view-pill" :class="{ 've-view-pill--bounce': pillBouncing }" role="group" aria-label="View suggestions">
            <CdxButton action="progressive" size="large" class="ve-view-pill__main" @click="viewSuggestions">
              <CdxIcon :icon="bannerDirection === 'up' ? cdxIconArrowUp : cdxIconArrowDown" />
              View suggestions
            </CdxButton>
            <CdxButton
              action="progressive"
              size="large"
              class="ve-view-pill__close"
              aria-label="Dismiss suggestions"
              @click="bannerDismissed = true"
            >
              <CdxIcon :icon="cdxIconClose" />
            </CdxButton>
          </div>
        </div>
      </aside>
    </div>

    <!-- Mobile: View suggestions banner -->
    <div
      v-if="isMobile && !review && suggestionsOn && !detecting && !sheetOpen && (onlyElsewhere || (pendingDisplayed.length && (discoverability ? !anyInView : !seenOnMobile))) && !bannerDismissed && !welcomeOpen && !beforeYouGoOpen && !pillHeld && !pillWaitsForAction"
      class="ve-mobile-banner"
    >
      <div
        class="ve-view-pill ve-view-pill--mobile"
        :class="{ 've-view-pill--bounce': pillBouncing }"
        role="group"
        aria-label="View suggestions"
      >
        <CdxButton action="progressive" size="large" class="ve-view-pill__main" @click="viewSuggestions">
          <CdxIcon :icon="bannerDirection === 'up' ? cdxIconArrowUp : cdxIconArrowDown" />
          View suggestions
        </CdxButton>
        <CdxButton
          action="progressive"
          size="large"
          class="ve-view-pill__close"
          aria-label="Dismiss suggestions"
          @click="bannerDismissed = true"
        >
          <CdxIcon :icon="cdxIconClose" />
        </CdxButton>
      </div>
    </div>

    <!-- Mobile: bottom sheet -->
    <div
      v-if="isMobile && sheetOpen && (sheetFinding || review || sheetMode === 'allReviewed')"
      ref="sheetRef"
      class="ve-sheet"
      :class="{ 've-sheet--check': (review ? currentReview : sheetFinding)?.mode === 'check', 've-sheet--entering': sheetEntering, 've-sheet--proximity': proximityStyled && !review }"
      role="dialog"
      :aria-label="review ? STR.reviewChanges : 'Suggestion'"
    >
      <template v-if="sheetMode === 'allReviewed'">
        <div class="ve-sheet__header ve-sheet__header--subtle">
          <CdxIcon :icon="cdxIconLightbulbOutline" />
          <div class="ve-sheet__title">No more suggestions</div>
          <button type="button" class="ve-sheet__icon-btn" aria-label="Close" @click="closeSheet"><CdxIcon :icon="cdxIconClose" /></button>
        </div>
        <p class="ve-sheet__text">{{ allReviewedText }}</p>
        <div class="ve-sheet__actions">
          <CdxButton @click="closeSheet">{{ completedSuggestionCount ? 'View more suggestions' : 'Continue editing' }}</CdxButton>
          <CdxButton v-if="completedSuggestionCount" action="progressive" @click="closeSheet(); publish()">{{ STR.publish }}</CdxButton>
        </div>
      </template>
      <template v-else-if="sheetMode === 'publishPath' && sheetFinding">
        <div class="ve-sheet__header ve-sheet__header--success">
          <CdxIcon :icon="cdxIconSuccess" />
          <div class="ve-sheet__title">{{ STR.successSuggestion }}</div>
          <button type="button" class="ve-sheet__icon-btn" aria-label="Close" @click="closeSheet"><CdxIcon :icon="cdxIconClose" /></button>
        </div>
        <p class="ve-sheet__text">Your change is ready to go live on Wikipedia. You can publish this change now or look for more to improve.</p>
        <div class="ve-sheet__actions">
          <CdxButton v-if="pendingSuggestions.length" @click="viewMore">View more</CdxButton>
          <CdxButton action="progressive" @click="closeSheet(); publish()">{{ STR.publish }}</CdxButton>
        </div>
      </template>
      <template v-else-if="(review ? currentReview : sheetFinding) as Finding">
        <div
          class="ve-sheet__body"
          :class="{
            've-sheet__body--dismiss': dismissingId === (review ? currentReview : sheetFinding)?.id,
            [`ve-sheet__body--roll-${rollDirection}`]: !!rollDirection,
          }"
        >
          <div class="ve-sheet__header">
            <!-- Off screen (mobile): the type icon becomes an arrow, and icon + title scroll back to the text. -->
            <div
              class="ve-sheet__lead"
              :class="{ 've-sheet__lead--back': !!sheetTargetDirection }"
              :role="sheetTargetDirection ? 'button' : undefined"
              :tabindex="sheetTargetDirection ? 0 : undefined"
              :aria-label="sheetTargetDirection ? `Go to suggestion: ${(review ? currentReview : sheetFinding)!.title}` : undefined"
              @click="onSheetGoBack"
              @keydown.enter.prevent="onSheetGoBack"
              @keydown.space.prevent="onSheetGoBack"
            >
              <span class="ve-sheet__icon">
                <CdxIcon
                  :icon="sheetTargetDirection === 'up' ? cdxIconArrowUp : sheetTargetDirection === 'down' ? cdxIconArrowDown : iconFor((review ? currentReview : sheetFinding)!)"
                />
                <CdxIcon
                  v-if="!sheetTargetDirection && badgeIcon((review ? currentReview : sheetFinding)!.type, (review ? currentReview : sheetFinding)!.mode)"
                  class="ve-icon-badge"
                  size="x-small"
                  :icon="badgeIcon((review ? currentReview : sheetFinding)!.type, (review ? currentReview : sheetFinding)!.mode)!"
                />
              </span>
              <div class="ve-sheet__heading">
                <div class="ve-sheet__title">{{ (review ? currentReview : sheetFinding)!.title }}</div>
                <div v-if="subheadingFor((review ? currentReview : sheetFinding)!)" class="ve-sheet__subheading">
                  {{ subheadingFor((review ? currentReview : sheetFinding)!) }}
                </div>
              </div>
            </div>
            <button v-if="!review" type="button" class="ve-sheet__icon-btn" aria-label="Close" @click="closeSheet">
              <CdxIcon :icon="cdxIconClose" />
            </button>
          </div>
          <FindingBody
            class="ve-sheet__finding"
            :finding="(review ? currentReview : sheetFinding)!"
            skin="mobile"
            :indicator="showIndicator((review ? currentReview : sheetFinding)!)"
            :busy="busyId === (review ? currentReview : sheetFinding)!.id"
            @act="(a, r) => act((review ? currentReview : sheetFinding)!, a, r)"
          />
        </div>
        <div v-if="pagerItems.length > 0" class="ve-sheet__pager">
          <span class="ve-sheet__count">{{ STR.nOfM(pagerIndex + 1, pagerItems.length) }}</span>
          <template v-if="pagerItems.length > 1">
            <CdxButton weight="quiet" :aria-label="review ? 'Previous check' : 'Previous suggestion'" :disabled="pagerIndex <= 0" @click="goTo(-1)">
              <CdxIcon class="ve-icon-flip" :icon="cdxIconExpand" />
            </CdxButton>
            <CdxButton weight="quiet" :aria-label="review ? 'Next check' : 'Next suggestion'" :disabled="pagerIndex >= pagerItems.length - 1" @click="goTo(1)">
              <CdxIcon :icon="cdxIconExpand" />
            </CdxButton>
          </template>
        </div>
      </template>
    </div>

    <!-- Toggle toasts: dark Minerva toast / Codex toast on desktop -->
    <div
      v-if="isMobile && toast"
      :key="toast.id"
      class="ve-mobile-toast"
      role="status"
      aria-live="polite"
    >
      <span>{{ toast.text }}</span>
    </div>
    <CdxToast v-else-if="toast" :key="toast.id" type="notice" prevent-user-dismiss>{{ toast.text }}</CdxToast>

    <!-- Discoverability, first time: welcome. Neutral Baby Globe, Wikimedia Foundation, CC BY-SA 4.0
         (https://commons.wikimedia.org/wiki/File:Neutral_Baby_Globe.gif), scaled down. -->
    <CdxDialog
      :open="welcomeOpen"
      class="ve-welcome"
      :class="{ 've-welcome--mobile': isMobile }"
      title="Discover ways to improve this article"
      use-close-button
      @update:open="onWelcomeOpen"
    >
      <p class="ve-welcome__text">
        There {{ welcomeCount === 1 ? 'is 1 suggestion' : `are ${welcomeCount} suggestions` }} to improve this
        article. They're optional guided tasks that you can complete or dismiss.
      </p>
      <img class="ve-welcome__image" :src="welcomeGlobe" width="320" height="256" alt="" />
      <template #footer>
        <div class="ve-leave__actions ve-leave__actions--stacked">
          <CdxButton :size="isMobile ? 'large' : 'medium'" action="progressive" weight="primary" @click="welcomeViewSuggestions">View suggestions</CdxButton>
          <CdxButton :size="isMobile ? 'large' : 'medium'" @click="welcomeNotNow">Not now</CdxButton>
        </div>
      </template>
    </CdxDialog>

    <!-- Discoverability, next times: leaving without changes while suggestions remain. -->
    <CdxDialog v-model:open="beforeYouGoOpen" class="ve-leave" title="Before you go" use-close-button>
      <p class="ve-before-you-go__text">There are some guided tasks to improve this article. Do you want to try them?</p>
      <CdxCheckbox v-model="beforeYouGoDontShow" class="ve-before-you-go__dont-show">Don’t show this again</CdxCheckbox>
      <template #footer>
        <div class="ve-leave__actions" :class="{ 've-leave__actions--stacked': isMobile }">
          <template v-if="isMobile">
            <CdxButton :size="isMobile ? 'large' : 'medium'" action="progressive" @click="beforeYouGoViewSuggestions">View suggestions</CdxButton>
            <CdxButton :size="isMobile ? 'large' : 'medium'" @click="beforeYouGoLeave">Leave the editor</CdxButton>
          </template>
          <template v-else>
            <CdxButton @click="beforeYouGoLeave">Leave the editor</CdxButton>
            <CdxButton action="progressive" @click="beforeYouGoViewSuggestions">View suggestions</CdxButton>
          </template>
        </div>
      </template>
    </CdxDialog>

    <CdxDialog v-model:open="leaveOpen" class="ve-leave" title="Are you sure?" use-close-button>
      Are you sure you want to leave editing mode without publishing first?
      <template #footer>
        <div class="ve-leave__actions" :class="{ 've-leave__actions--stacked': isMobile }">
          <CdxButton :size="isMobile ? 'large' : 'medium'" action="destructive" @click="discardEdits">Discard edits</CdxButton>
          <CdxButton :size="isMobile ? 'large' : 'medium'" @click="leaveOpen = false">Continue editing</CdxButton>
        </div>
      </template>
    </CdxDialog>

    <CitoidDialog
      :open="!!citoid"
      :skin="skin"
      :host="page.host"
      :page-title="page.title"
      :anchor="citoid?.anchor ?? null"
      :replace="citoid?.replace"
      :initial-query="citoid?.query"
      :references="existingReferences"
      @insert="onCitationInsert"
      @cancel="closeCitoid"
    />

    <PublishDialog
      :open="saveOpen"
      :skin="skin"
      :logged-in="user !== 'logged-out'"
      :diff="saveDiff"
      @close="saveOpen = false"
      @publish="onSaved"
    />

    <VeDialogs
      :kind="dialog?.kind ?? null"
      :host="page.host"
      :initial="dialog?.initial"
      :fields="dialog?.fields"
      @submit="onDialogSubmit"
      @cancel="dialog = null"
    />
  </div>
</template>

<style scoped>
.ve-editor {
  position: relative;
}

.ve-editor__layout {
  position: relative;
  /* Keep child margins inside, so the mobile gutter spans the "Edit full page" areas too. */
  display: flow-root;
}

.ve-editor__tagline {
  margin: var(--spacing-50, 8px) 0 0;
  padding: 0;
  font-family: var(--font-family-base);
  font-size: var(--font-size-small, 14px);
  color: var(--color-base);
}

/* Minerva edit mode: second-level headings styled as on desktop (Vector). */
.ve-editor[data-skin='mobile'] .ve-editor__surface :deep(h2) {
  font-family: 'Linux Libertine', Georgia, Times, 'Source Serif 4', serif;
  font-size: 24px;
  font-weight: 400;
  line-height: 34px;
  margin: 0 0 14.4px;
  padding: 12px 0 4.08px;
  border-bottom: 1px solid #a2a9b1;
  color: var(--color-emphasized, #101418);
}

/* While the editor loads, the article stays visible but faded. */
.ve-editor--loading .ve-editor__surface {
  opacity: 0.5;
  pointer-events: none;
}

.ve-leave__actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}

.ve-leave__actions--stacked {
  flex-direction: column;
}

.ve-leave__actions--stacked .cdx-button {
  width: 100%;
  max-width: none;
}

/* Discoverability: "Before you go" */
.ve-before-you-go__text {
  margin: 0;
}

.ve-before-you-go__dont-show {
  margin: 16px 0 0;
}

/* Discoverability: welcome dialog */
.ve-welcome__text {
  margin: 0;
}

.ve-welcome__image {
  display: block;
  width: 100%;
  max-width: 240px;
  height: auto;
  margin: 16px auto 0;
}

/* Discoverability nudges */
.ve-view-pill.ve-view-pill--bounce {
  animation:
    ve-pill-in 220ms ease,
    ve-nudge-bounce 2s ease-in-out 220ms infinite;
}

.ve-card.ve-card--bounce {
  animation: ve-nudge-bounce 2s ease-in-out infinite;
}

@keyframes ve-nudge-bounce {
  0% {
    transform: translateY(0);
    animation-timing-function: cubic-bezier(0.4, 0, 1, 1);
  }
  20% {
    transform: translateY(-7px);
    animation-timing-function: cubic-bezier(0, 0, 0.4, 1);
  }
  38% {
    transform: translateY(0);
    animation-timing-function: ease-in;
  }
  50% {
    transform: translateY(-3px);
    animation-timing-function: ease-out;
  }
  62%,
  100% {
    transform: translateY(0);
  }
}

.ve-gutter__mark--pulse::after {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background-color: rgba(51, 102, 204, 0.2);
  transform: translate(-50%, -50%);
  animation: ve-mark-pulse 1.5s ease-out infinite;
  pointer-events: none;
}

.ve-gutter__mark--pulse .cdx-icon {
  position: relative;
  z-index: 1;
}

@keyframes ve-mark-pulse {
  0% {
    box-shadow: 0 0 0 0 rgba(51, 102, 204, 0.4);
  }
  70% {
    box-shadow: 0 0 0 17px rgba(51, 102, 204, 0);
  }
  100% {
    box-shadow: 0 0 0 0 rgba(51, 102, 204, 0);
  }
}

.ve-gutter__mark--bounce .cdx-icon {
  animation: ve-mark-bounce 3.2s ease-in-out infinite;
}

@keyframes ve-mark-bounce {
  0%,
  100% {
    transform: translateY(0);
  }
  12% {
    transform: translateY(-6px);
  }
  24% {
    transform: translateY(0);
  }
  36% {
    transform: translateY(-3px);
  }
  48% {
    transform: translateY(0);
  }
}

@media (prefers-reduced-motion: reduce) {
  .ve-view-pill.ve-view-pill--bounce,
  .ve-card.ve-card--bounce,
  .ve-gutter__mark--pulse::after,
  .ve-gutter__mark--bounce .cdx-icon {
    animation: none;
  }
}

.ve-editor :deep(.ve-section-hidden) {
  display: none !important;
}

/* Invisible templates: puzzle chip with the template name (VE's invisible icon). */
.ve-editor__surface :deep(.ve-ce-focusableNode-invisible) {
  display: inline-block !important;
  vertical-align: middle;
  margin: -0.7em 0 -0.6em;
  width: auto;
}

.ve-editor__surface :deep(p.ve-show-empty) {
  display: block !important;
}

.ve-editor__surface :deep(.ve-template-chip) {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  min-height: 32px;
  padding: 5px 6px;
  border-radius: 2px;
  opacity: 0.5;
  font-family: var(--font-family-base, sans-serif);
  font-size: 0.875rem;
  font-style: normal;
  font-weight: var(--font-weight-bold, 700);
  line-height: 20px;
  color: var(--color-base, #202122);
  cursor: default;
  user-select: none;
  vertical-align: middle;
}

.ve-editor__surface :deep(.ve-template-chip__icon) {
  display: inline-flex;
  width: 20px;
  height: 20px;
}

.ve-editor__surface :deep(.ve-template-chip__label) {
  max-width: 15em;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.ve-editor__surface :deep(.ve-newline) {
  margin: 0 4px;
  color: var(--color-base, #202122);
  user-select: none;
}

/* "Edit full page" (ArticleTarget switchFull): centred button over faded skeleton lines. */
.ve-full-page {
  position: relative;
  isolation: isolate;
  display: flex;
  justify-content: center;
  margin: 2.5em 0;
}

/* Same width as the article content (which leaves room for the suggestions gutter). */
.ve-editor[data-skin='mobile'].ve-editor--rail .ve-full-page {
  margin-right: 60px;
}

.ve-full-page {
  align-items: flex-start;
}

/* Room for the skeleton lines under the button (so the gutter runs behind them too). */
.ve-full-page--bottom {
  margin-bottom: 1.5em;
  padding-bottom: 3.5em;
}

.ve-full-page__btn {
  box-shadow: 0 2px 2px 0 rgba(0, 0, 0, 0.25);
}

.ve-full-page__skeleton {
  position: absolute;
  left: 0;
  width: 100%;
  z-index: -1;
}

.ve-full-page--top .ve-full-page__skeleton {
  top: -2.5em;
}

.ve-full-page--bottom .ve-full-page__skeleton {
  top: -1em;
}

.ve-full-page__skeleton > div {
  height: 20px;
  margin-bottom: 4px;
  border-radius: 2px;
  background: var(--background-color-interactive, #eaecf0);
}

.ve-full-page__skeleton > div:nth-child(1) {
  width: 80%;
}

.ve-full-page__skeleton > div:nth-child(4) {
  width: 70%;
}

.ve-full-page--top .ve-full-page__skeleton > div:nth-child(1) { opacity: 0.15; }
.ve-full-page--top .ve-full-page__skeleton > div:nth-child(2) { opacity: 0.3; }
.ve-full-page--top .ve-full-page__skeleton > div:nth-child(3) { opacity: 0.45; }
.ve-full-page--top .ve-full-page__skeleton > div:nth-child(4) { opacity: 0.6; }
.ve-full-page--bottom .ve-full-page__skeleton > div:nth-child(1) { opacity: 0.6; }
.ve-full-page--bottom .ve-full-page__skeleton > div:nth-child(2) { opacity: 0.45; }
.ve-full-page--bottom .ve-full-page__skeleton > div:nth-child(3) { opacity: 0.3; }
.ve-full-page--bottom .ve-full-page__skeleton > div:nth-child(4) { opacity: 0.15; }

/* Suggestions outside the section: lightbulb with a divider and a blue dot. */
.ve-full-page__indicator {
  position: relative;
  display: inline-flex;
  margin: 0 -4px 0 10px;
  border-left: 4px solid transparent;
  box-shadow: -1px 0 0 var(--border-color-base, #a2a9b1);
}

.ve-full-page__indicator::after {
  content: '';
  position: absolute;
  top: 0;
  right: 0;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--background-color-progressive, #36c);
  border: 1px solid var(--border-color-inverted, #fff);
}

/* Invisible templates: puzzle chip with the template name (VE's invisible icon). */
.ve-editor__surface :deep(.ve-ce-focusableNode-invisible) {
  display: inline-block !important;
  vertical-align: middle;
  margin: -0.7em 0 -0.6em;
  width: auto;
}

.ve-editor__surface :deep(p.ve-show-empty) {
  display: block !important;
}

.ve-editor__surface :deep(.ve-template-chip) {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  min-height: 32px;
  padding: 5px 6px;
  border-radius: 2px;
  opacity: 0.5;
  font-family: var(--font-family-base, sans-serif);
  font-size: 0.875rem;
  font-style: normal;
  font-weight: var(--font-weight-bold, 700);
  line-height: 20px;
  color: var(--color-base, #202122);
  cursor: default;
  user-select: none;
  vertical-align: middle;
}

.ve-editor__surface :deep(.ve-template-chip__icon) {
  display: inline-flex;
  width: 20px;
  height: 20px;
}

.ve-editor__surface :deep(.ve-template-chip__label) {
  max-width: 15em;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.ve-editor__surface :deep(.ve-newline) {
  margin: 0 4px;
  color: var(--color-base, #202122);
  user-select: none;
}

.ve-editor__surface-wrap {
  position: relative;
  min-width: 0;
}

.ve-editor__surface {
  outline: none;
  position: relative;
  z-index: 1;
  padding-block: var(--spacing-100, 16px) var(--spacing-150, 24px);
  caret-color: var(--color-base, #202122);
}

.ve-editor__surface :deep(a) {
  cursor: text;
}

.ve-editor__highlights {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 0;
}

/* Highlight states (original prototype colours) */
.ve-hl {
  position: absolute;
  border-radius: 2px;
  background-color: rgba(234, 236, 240, 0.65);
  transition: background-color 100ms ease;
}

.ve-hl--hover,
.ve-hl--selected {
  background-color: var(--background-color-progressive-subtle, #e8eeff);
}

.ve-hl--check.ve-hl--default {
  background-color: rgba(253, 242, 213, 0.75);
}

.ve-hl--check.ve-hl--hover,
.ve-hl--check.ve-hl--selected {
  background-color: var(--background-color-warning-subtle, #fdf2d5);
}

.ve-hl--success {
  background-color: var(--background-color-success-subtle, #dff2eb);
}

/* Minerva overlay (Mock settings → "Overlay when opening a suggestion"). */
.ve-veil {
  position: absolute;
  left: -16px;
  right: -16px;
  z-index: 4;
  background-color: var(--background-color-backdrop-light, rgba(255, 255, 255, 0.65));
}
.ve-veil--above {
  bottom: auto;
  top: -100vh;
}
.ve-veil--below {
  bottom: 0;
}
.ve-veil-enter-active,
.ve-veil-leave-active {
  transition: opacity var(--transition-duration-medium, 250ms) var(--transition-timing-function-system, ease);
}
.ve-veil-enter-from,
.ve-veil-leave-to {
  opacity: 0;
}

/* …and the selected highlight wipes in from left to right. */
.ve-editor--veil .ve-hl--selected {
  animation: ve-hl-wipe var(--transition-duration-medium, 250ms) var(--transition-timing-function-user, ease-out) both;
}
@keyframes ve-hl-wipe {
  from {
    clip-path: inset(0 100% 0 0);
  }
  to {
    clip-path: inset(0 0 0 0);
  }
}
@media (prefers-reduced-motion: reduce) {
  .ve-editor--veil .ve-hl--selected {
    animation: none;
  }
}

/*
 * Minerva "Proximity": the selected highlight wipes in left to right after the scroll ends.
 * A one-colour gradient grows from 0% to 100% wide, one line after another from the top down.
 */
@media (prefers-reduced-motion: no-preference) {
  .ve-hl.ve-hl--selected.ve-hl--wipe-pending,
  .ve-hl.ve-hl--selected.ve-hl--wipe {
    --ve-wipe-color: var(--background-color-progressive-subtle, #e8eeff);
    background-color: transparent;
    background-image: linear-gradient(var(--ve-wipe-color), var(--ve-wipe-color));
    background-repeat: no-repeat;
    background-size: 0% 100%;
    -webkit-box-decoration-break: clone;
    box-decoration-break: clone;
    transition: none;
  }
  .ve-hl.ve-hl--check.ve-hl--wipe-pending,
  .ve-hl.ve-hl--check.ve-hl--wipe {
    --ve-wipe-color: var(--background-color-warning-subtle, #fdf2d5);
  }
  .ve-hl.ve-hl--selected.ve-hl--wipe {
    animation: ve-hl-grow 400ms cubic-bezier(0.23, 1, 0.32, 1) var(--ve-wipe-delay, 0ms) both;
  }
}
@keyframes ve-hl-grow {
  from {
    background-size: 0% 100%;
  }
  to {
    background-size: 100% 100%;
  }
}

/* Mock settings → "Just rail", and Minerva "Colored bottom sheet": unselected highlights have
   no background, only the rail. */
.ve-editor--hl-rail .ve-hl--default,
.ve-editor--near .ve-hl--default {
  background-color: var(--background-color-transparent, transparent);
}

/* "No highlighted text when unselected": none for suggestions, a faint one (40%) for checks. */
.ve-editor--quiet .ve-hl--suggestion.ve-hl--default {
  background-color: var(--background-color-transparent, transparent);
}
.ve-editor--quiet .ve-hl--check.ve-hl--default {
  background-color: color-mix(in srgb, var(--background-color-warning-subtle, #fdf2d5) 40%, transparent);
}

.ve-hl-bar {
  position: absolute;
  left: -12px;
  width: 2px;
  border-radius: 1px;
  background-color: var(--color-progressive, #36c);
}

.ve-hl-bar--check {
  background-color: var(--border-color-warning, #987027);
}

/* Desktop "No highlighted text when unselected": thinner rail when unselected (1.5px / 2px). */
.ve-editor--quiet .ve-hl-bar {
  width: 1.5px;
}
.ve-editor--quiet .ve-hl-bar--selected {
  width: 2px;
}

.ve-hl-bar--success {
  background-color: var(--color-success, #14866d);
}

/* Review: dim everything except the checked blocks */
.ve-editor__surface--review > :deep(*) {
  opacity: 0.4;
}

.ve-editor__surface--review :deep(section) {
  opacity: 1;
}

.ve-editor__surface--review :deep(section > *:not(section):not(:has(.ve-review-focus)):not(.ve-review-focus)) {
  opacity: 0.4;
}

/* ── Desktop sidebar ── */
/* The sidebar sits outside the article column (which keeps its reading width). */
.ve-sidebar {
  position: absolute;
  top: 0;
  bottom: 0;
  left: calc(100% + 24px);
  width: 325px;
}

.ve-card--dismiss {
  pointer-events: none;
  animation: ve-card-dismiss var(--transition-duration-base, 100ms) var(--transition-timing-function-user, ease-out) forwards;
}

@keyframes ve-card-dismiss {
  to {
    opacity: 0;
    translate: 120px 0;
  }
}

.ve-card {
  position: absolute;
  left: 0;
  width: 100%;
  background-color: var(--background-color-base, #fff);
  border: 1px solid #dadde3;
  border-radius: var(--border-radius-base, 2px);
  overflow: hidden;
  transition:
    top var(--transition-duration-medium, 250ms) var(--transition-timing-function-system, ease),
    border-color 0.2s ease,
    box-shadow 0.2s ease;
  user-select: none;
  z-index: 1;
}

/* Not laid out yet: no slide from top: 0 into place. */
.ve-card--unplaced {
  visibility: hidden;
  transition: none;
}

.ve-card--hover {
  border-color: #3056a9;
}

.ve-card--hover .ve-card__header {
  background-color: var(--background-color-progressive-subtle, #e8eeff);
}

.ve-card--expanded {
  border-color: #6485d1;
  box-shadow:
    0 4px 8px 0 rgba(0, 0, 0, 0.06),
    0 0 16px 0 rgba(0, 0, 0, 0.06);
  z-index: 2;
}

.ve-card--expanded .ve-card__header {
  background-color: var(--background-color-progressive-subtle, #e8eeff);
}

.ve-card--check {
  border-color: var(--border-color-base, #a2a9b1);
}

.ve-card--check .ve-card__icon .cdx-icon {
  color: var(--color-icon-warning, #ab7f2a);
}

.ve-card--check .ve-card__title {
  font-weight: var(--font-weight-bold, 700);
}

.ve-card--check.ve-card--hover {
  border-color: #735421;
}

.ve-card--check.ve-card--hover .ve-card__header,
.ve-card--check.ve-card--expanded .ve-card__header {
  background-color: var(--background-color-warning-subtle, #fdf2d5);
}

.ve-card--check.ve-card--expanded {
  border-color: var(--color-icon-warning, #ab7f2a);
}

.ve-card--success,
.ve-card--success.ve-card--hover,
.ve-card--check.ve-card--success,
.ve-card--check.ve-card--success.ve-card--expanded,
.ve-card--check.ve-card--success.ve-card--hover {
  border-color: var(--border-color-base, #a2a9b1);
}

.ve-card__header {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  width: 100%;
  min-height: 40px;
  padding: 10px 12px;
  border: none;
  background: transparent;
  text-align: left;
  font: inherit;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.ve-card__header--static,
.ve-card--success .ve-card__header {
  cursor: default;
  background-color: var(--background-color-base, #fff) !important;
}

.ve-card--success .ve-card__content {
  border-top: 1px solid var(--border-color-muted, #dadde3);
}

/* "Contextual icons V2": x-small contextual badge at the lightbulb's bottom-right. */
.ve-icon-badge.cdx-icon {
  position: absolute;
  right: -7px;
  bottom: -3px;
  pointer-events: none;
}

.ve-gutter__mark .ve-icon-badge.cdx-icon {
  right: -6px;
  bottom: -4px;
}

.ve-sheet__lead {
  flex: 1;
  display: flex;
  align-items: flex-start;
  gap: 8px;
  min-width: 0;
}

.ve-sheet__lead--back {
  cursor: pointer;
}

.ve-sheet__icon {
  position: relative;
  display: inline-flex;
  align-items: center;
  height: 26px;
  flex-shrink: 0;
}

.ve-card__icon {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 20px;
  height: 24px;
  flex-shrink: 0;
}

.ve-card__icon .cdx-icon {
  color: var(--color-progressive, #36c);
}

.ve-card__icon--success .cdx-icon {
  color: var(--color-success, #14866d);
}

.ve-card__icon--subtle .cdx-icon,
.ve-sheet__header--subtle > .cdx-icon {
  color: var(--color-subtle, #54595d) !important;
}

.ve-card__title--bold {
  font-weight: 700;
}

.ve-card__close {
  display: inline-flex;
  margin-left: auto;
  padding: 2px;
  border: 0;
  background: transparent;
  color: var(--color-base, #202122);
  cursor: pointer;
}

.ve-card__close .cdx-icon {
  color: var(--color-base, #202122);
}

.ve-card__heading {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 4px;
  min-width: 0;
}

.ve-card__subheading,
.ve-sheet__subheading {
  font-size: var(--font-size-x-small, 12px);
  font-style: italic;
  color: var(--color-subtle, #54595d);
  line-height: 16px;
}

.ve-sheet__heading {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

/* Start icon: centred on the title's first line (26px line height). */
.ve-sheet__header > .cdx-icon {
  margin-block: 3px;
  flex-shrink: 0;
}

.ve-card__title {
  flex: 1;
  font-size: var(--font-size-medium, 16px);
  line-height: 24px;
  color: var(--color-base, #202122);
}

.ve-card__content {
  padding: 12px;
  display: flex;
  flex-direction: column;
  gap: 16px;
  user-select: text;
}

.ve-card__text {
  margin: 0;
  font-size: var(--font-size-medium, 16px);
  line-height: 24px;
  color: var(--color-subtle, #54595d);
}

.ve-card__actions {
  display: flex;
  gap: 8px;
}


.ve-review-heading {
  position: absolute;
  left: 0;
  right: 0;
  padding-bottom: 12px;
  border-bottom: 1px solid var(--border-color-subtle, #c8ccd1);
  font-size: var(--font-size-medium, 16px);
  font-weight: var(--font-weight-bold, 700);
  line-height: 24px;
  color: var(--color-base, #202122);
}

.ve-review-pager {
  position: absolute;
  left: 0;
  right: 0;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 4px;
  font-size: var(--font-size-medium, 16px);
  color: var(--color-subtle, #54595d);
}

.ve-card__pager {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 4px;
  padding-top: 8px;
  border-top: 1px solid var(--border-color-muted, #dadde3);
  font-size: var(--font-size-medium, 16px);
  color: var(--color-subtle, #54595d);
}

.ve-icon-flip {
  transform: rotate(180deg);
}

.ve-success-check {
  stroke-dasharray: 20;
  stroke-dashoffset: 20;
  animation: ve-check-draw 380ms ease 100ms forwards;
}

@keyframes ve-check-draw {
  to {
    stroke-dashoffset: 0;
  }
}

/* View suggestions pill */
/*
 * Fixed to the window over the sidebar column (left/width set from the
 * sidebar's position): at the bottom, or under the toolbar when the nearest
 * suggestion is above.
 */
.ve-view-pill-wrap {
  position: fixed;
  bottom: 16px;
  display: flex;
  justify-content: center;
  pointer-events: none;
  z-index: 11;
}

.ve-view-pill-wrap--up {
  top: 58px;
  bottom: auto;
}

/* "View suggestions": a pill-shaped group of two normal progressive buttons. */
.ve-view-pill {
  pointer-events: auto;
  display: inline-flex;
  border-radius: 9999px;
  box-shadow:
    0 4px 4px 0 rgba(0, 0, 0, 0.06),
    0 0 8px 0 rgba(0, 0, 0, 0.06);
  animation: ve-pill-in 220ms ease;
}

.ve-view-pill .cdx-button {
  border-radius: 0;
}

.ve-view-pill__main.cdx-button {
  border-radius: 9999px 0 0 9999px;
  padding-inline: 16px 12px;
}

.ve-view-pill__close.cdx-button {
  margin-inline-start: -1px;
  border-radius: 0 9999px 9999px 0;
  padding-inline: 10px 14px;
}

@keyframes ve-pill-in {
  from {
    transform: scaleY(0.1);
    opacity: 0;
  }
  to {
    transform: scaleY(1);
    opacity: 1;
  }
}

/* ── Mobile ── */
.ve-editor[data-skin='mobile'] {
  padding-bottom: 88px;
}

.ve-editor[data-skin='mobile'].ve-editor--rail .ve-editor__surface-wrap {
  padding-right: 60px;
}

.ve-editor[data-skin='mobile'].ve-editor--rail .ve-editor__layout::after {
  content: '';
  position: absolute;
  /* Up to the fixed toolbar: over the page's 48px toolbar padding and the 6px
     of Minerva header still showing under the toolbar. */
  top: -54px;
  right: -16px;
  width: 44px;
  height: calc(100% + 54px);
  background-color: var(--background-color-neutral-subtle, #f8f9fa);
  border-left: 1px solid var(--border-color-muted, #dadde3);
  pointer-events: none;
}

.ve-editor[data-skin='mobile'] .ve-hl {
  border-radius: 0;
}

/* Minerva edit mode: the infobox spans the full content width, the same as the article text. */
.ve-editor[data-skin='mobile'] .ve-editor__surface :deep(table.infobox) {
  float: none;
  box-sizing: border-box;
  width: 100% !important;
  max-width: 100% !important;
  margin-left: 0;
  margin-right: 0;
}

/* {{Multiple image}} inside the infobox: shrink its fixed-width rows to fit inside the box. */
.ve-editor[data-skin='mobile'] .ve-editor__surface :deep(.infobox .multiimageinner) {
  box-sizing: border-box;
  width: 100% !important;
  max-width: 100% !important;
}

.ve-editor[data-skin='mobile'] .ve-editor__surface :deep(.infobox .multiimageinner .trow) {
  flex-wrap: nowrap;
}

.ve-editor[data-skin='mobile'] .ve-editor__surface :deep(.infobox .multiimageinner .tsingle) {
  /* The inline width stays the flex basis, so images keep their proportions while shrinking. */
  flex-shrink: 1;
  min-width: 0;
  max-width: none !important;
}

.ve-editor[data-skin='mobile'] .ve-editor__surface :deep(.infobox .multiimageinner .tsingle > div:first-child) {
  max-width: 100%;
}

.ve-editor[data-skin='mobile'] .ve-editor__surface :deep(.infobox .multiimageinner .tsingle img) {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.ve-gutter {
  position: absolute;
  top: 0;
  right: -16px;
  width: 44px;
  height: 100%;
  z-index: 3;
}

.ve-gutter__mark {
  position: absolute;
  left: 12px;
  width: 20px;
  height: 20px;
  padding: 0;
  border: 0;
  background: transparent;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}

.ve-gutter__mark::before {
  content: '';
  position: absolute;
  left: -13px;
  top: 0;
  /* 1.5px; 2px only for the selected suggestion/check. */
  width: 1.5px;
  /* The rail covers the highlighted lines (or the whole paragraph for stacked suggestions). */
  height: var(--ve-rail-height, 100%);
  border-radius: 2px;
  background-color: var(--color-progressive, #36c);
}

.ve-gutter__mark--selected::before {
  width: 2px;
}

.ve-gutter__mark .cdx-icon {
  color: var(--color-progressive, #36c);
}

.ve-gutter__mark--check .cdx-icon {
  color: var(--color-icon-warning, #ab7f2a);
}

.ve-gutter__mark--check::before {
  background-color: var(--color-icon-warning, #ab7f2a);
}

.ve-gutter__mark--success::before {
  display: none;
}

/* Proximity: the rail triggers are Codex small quiet buttons (24px), tinted when selected. */
.ve-editor--proximity .ve-gutter__mark.cdx-button {
  left: 10px;
  margin-top: -2px;
  /* Codex buttons clip overflow; the rail line and count sit outside the button. */
  overflow: visible;
}

.ve-editor--proximity .ve-gutter__mark.cdx-button::before {
  left: -11px;
  top: 2px;
}

.ve-editor--proximity .ve-gutter__mark--selected.cdx-button {
  background-color: var(--background-color-progressive-subtle, #f1f4fd);
}

.ve-editor--proximity .ve-gutter__mark--check.cdx-button .cdx-icon {
  color: var(--color-warning, #886425);
}

.ve-editor--proximity .ve-gutter__mark--check.ve-gutter__mark--selected.cdx-button {
  background-color: var(--background-color-warning-subtle, #fdf2d5);
}

.ve-gutter__count {
  position: absolute;
  bottom: -6px;
  right: -8px;
  min-width: 14px;
  height: 14px;
  padding: 0 2px;
  border-radius: 2px;
  background: var(--background-color-progressive, #36c);
  color: var(--color-inverted, #fff);
  font-size: 10px;
  font-weight: var(--font-weight-bold, 700);
  line-height: 14px;
}

.ve-mobile-banner {
  position: fixed;
  left: 0;
  right: 0;
  bottom: 16px;
  display: flex;
  justify-content: center;
  z-index: 70;
  animation: ve-bar-up 500ms cubic-bezier(0, 0, 0.2, 1) both;
}


@keyframes ve-bar-up {
  from {
    transform: translateY(100%);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.ve-sheet {
  position: fixed;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 80;
  padding: 0 16px;
  background: var(--background-color-base, #fff);
  border-top: 1px solid var(--border-color-subtle, #c8ccd1);
  box-shadow:
    0 4px 4px 0 rgba(0, 0, 0, 0.06),
    0 0 8px 0 rgba(0, 0, 0, 0.06);
  transform: translateY(0);
  transition: transform 220ms ease;
  max-height: 70vh;
  overflow-y: auto;
}

.ve-sheet--entering {
  transform: translateY(100%);
}

.ve-sheet__header {
  display: flex;
  /* Icon and close button line up with the title's first line (26px), not the block's middle. */
  align-items: flex-start;
  gap: 8px;
  min-height: 44px;
  margin: 0 -16px;
  /* 9 + 26 + 8 + 1px border = 44px, the height of a one-line header. */
  padding: 9px 16px 8px;
  box-sizing: border-box;
  border-bottom: 1px solid var(--border-color-muted, #eaecf0);
}

/* Proximity: the suggestion/check part of the sheet is tinted; the pager stays white. */
.ve-sheet--proximity .ve-sheet__body {
  margin: 0 -16px;
  padding: 0 16px;
  background-color: var(--background-color-progressive-subtle, #f1f4fd);
}

.ve-sheet--proximity.ve-sheet--check .ve-sheet__body {
  background-color: var(--background-color-warning-subtle, #fdf2d5);
}

.ve-sheet__header .cdx-icon {
  color: var(--color-progressive, #36c);
}

.ve-sheet--check .ve-sheet__header > .cdx-icon,
.ve-sheet--check .ve-sheet__header .cdx-icon:first-child {
  color: var(--color-warning, #886425) !important;
}

.ve-sheet--check .ve-sheet__header .cdx-icon {
  color: var(--color-icon-warning, #ab7f2a);
}

.ve-sheet__header--success > .cdx-icon {
  color: var(--color-success, #14866d);
}

.ve-sheet .ve-sheet__header .ve-sheet__icon-btn .cdx-icon {
  color: var(--color-base, #202122) !important;
}

.ve-sheet__title {
  font-size: var(--font-size-medium, 16px);
  font-weight: 600;
  color: var(--color-base, #202122);
}

.ve-sheet__icon-btn {
  display: inline-flex;
  margin-left: auto;
  margin-block: -1px;
  border: none;
  background: transparent;
  padding: 4px;
  cursor: pointer;
}

.ve-sheet__finding {
  padding: 8px 0 16px;
}

.ve-sheet__text {
  margin: 0;
  padding: 8px 0 16px;
  font-size: var(--font-size-medium, 16px);
  line-height: 24px;
  color: var(--color-subtle, #54595d);
}

.ve-sheet__actions {
  display: flex;
  gap: 8px;
  margin-bottom: 16px;
}

.ve-sheet__pager {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 16px;
  min-height: 38px;
  margin: 0 -16px;
  padding: 0 16px;
  border-top: 1px solid var(--border-color-muted, #dadde3);
}

.ve-sheet__count {
  font-size: var(--font-size-medium, 16px);
  color: var(--color-subtle, #54595d);
}

.ve-sheet__body--dismiss {
  animation: ve-dismiss-right var(--transition-duration-medium, 250ms) var(--transition-timing-function-user, ease-out) forwards;
}

@keyframes ve-dismiss-right {
  to {
    opacity: 0;
    transform: translateX(40px);
  }
}

.ve-sheet__body--roll-next {
  animation: ve-roll-next 280ms cubic-bezier(0.23, 1, 0.32, 1);
}

.ve-sheet__body--roll-prev {
  animation: ve-roll-prev 280ms cubic-bezier(0.23, 1, 0.32, 1);
}

@keyframes ve-roll-next {
  from {
    transform: translateY(24px);
    opacity: 0;
  }
}

@keyframes ve-roll-prev {
  from {
    transform: translateY(-24px);
    opacity: 0;
  }
}

.ve-mobile-toast {
  position: fixed;
  top: 60px;
  left: 50%;
  transform: translateX(-50%);
  width: max-content;
  max-width: calc(100vw - 32px);
  padding: 10px 16px;
  border-radius: 2px;
  background: #202122;
  color: #fff;
  font-size: var(--font-size-small, 14px);
  line-height: 20px;
  z-index: 220;
}

</style>

<style>
/* Vector suggestion toggle toast (teleported to body, so scoped via :has): no info icon, 14px text. */
body:has(.ve-editor) .cdx-toast .cdx-message__icon--vue {
  display: none;
}

/* Vector toasts: always 14px text. */
.cdx-toast .cdx-message__content {
  font-size: var(--font-size-small, 14px);
}
</style>
