<script setup lang="ts">
import { computed, ref, watch } from 'vue'

import {
  CdxButton,
  CdxCheckbox,
  CdxField,
  CdxRadio,
  CdxSelect,
  CdxTab,
  CdxTabs,
  CdxTextInput,
  CdxToggleSwitch,
  CdxTooltip as vTooltip,
} from '@wikimedia/codex'

import SuggestionSettingsPanel from '@/components/settings/SuggestionSettingsPanel.vue'
import { suggestionSettings } from '@/components/visual-editor/settings'
import { useCodexBuild } from '@/composables/useCodexBuild'
import { useConfig } from '@/composables/useConfig'
import { useSkin } from '@/composables/useSkin'
import {
  CONFIG_MOCK_EDITOR_EDIT_COUNT_SELECT_ITEMS,
  CONFIG_USER_MENU_ITEMS,
  formatPageList,
  parsePageList,
} from '@/config'

import './settingsPanel.css'

const {
  user,
  realUsername,
  lang,
  currentUserPageLists,
  isCurrentUserPageListsModified,
  setCurrentUserPageList,
  resetCurrentUserPageLists,
  mockEditorEditCount,
} = useConfig()

/** Mock settings opens on Suggestions by default, then on whichever tab was last selected. */
const TAB_KEY = 'protowiki:mock-settings:tab'
const TABS = ['user-type', 'suggestions', 'other']
function savedTab(): string {
  try {
    const t = localStorage.getItem(TAB_KEY)
    if (t && TABS.includes(t)) return t
  } catch {
    /* storage unavailable */
  }
  return 'suggestions'
}
const activeTab = ref(savedTab())
/** "Show Codex visual changes": switches between stock Codex and the committed Codex patch (reloads the page). */
const { canToggleVariant, usePatchedCodex, setUsePatchedCodex, switching } = useCodexBuild()
const skin = useSkin()
watch(activeTab, (t) => {
  try {
    localStorage.setItem(TAB_KEY, t)
  } catch {
    /* storage unavailable */
  }
})

const userMenuItems = computed(() =>
  CONFIG_USER_MENU_ITEMS.map((item) =>
    item.value === user.value && isCurrentUserPageListsModified.value
      ? { ...item, label: `${item.label} (modified)` }
      : item,
  ),
)

const watchlistText = computed({
  get: () => formatPageList(currentUserPageLists.value.watchlist),
  set: (value: string) => setCurrentUserPageList('watchlist', parsePageList(value)),
})

const readingListText = computed({
  get: () => formatPageList(currentUserPageLists.value.readingList),
  set: (value: string) => setCurrentUserPageList('readingList', parsePageList(value)),
})

const editedPagesText = computed({
  get: () => formatPageList(currentUserPageLists.value.editedPages),
  set: (value: string) => setCurrentUserPageList('editedPages', parsePageList(value)),
})
</script>

<template>
  <div class="settings-panel user-settings-panel">
    <div class="settings-panel__intro">
      <h2 class="settings-panel__title">Mock settings</h2>
      <p class="settings-panel__description">
        Preview supported prototypes from different perspectives.
      </p>
    </div>
    <CdxTabs v-model:active="activeTab" class="user-settings-panel__tabs">
      <CdxTab name="user-type" label="User type">
        <div class="user-settings-panel__fields">
          <CdxField>
            <template #label>Preset</template>
            <div class="settings-panel__row">
              <CdxSelect
                v-model:selected="user"
                class="settings-panel__input"
                :menu-items="userMenuItems"
                default-label="New user"
              />
              <CdxButton
                v-tooltip="!isCurrentUserPageListsModified ? 'Already set to default' : undefined"
                weight="quiet"
                :disabled="!isCurrentUserPageListsModified"
                @click="resetCurrentUserPageLists"
              >
                Reset
              </CdxButton>
            </div>
          </CdxField>
          <CdxField class="user-settings-panel__wiki-field">
            <template #label>Wiki</template>
            <CdxTextInput v-model="lang" class="settings-panel__input" />
          </CdxField>
          <CdxField v-if="user !== 'logged-out' && user !== 'real'">
            <template #label>Edits</template>
            <CdxSelect
              v-model:selected="mockEditorEditCount"
              class="settings-panel__input"
              :menu-items="CONFIG_MOCK_EDITOR_EDIT_COUNT_SELECT_ITEMS"
            />
          </CdxField>
          <CdxField v-if="user === 'real'">
            <template #label>Username</template>
            <CdxTextInput v-model="realUsername" class="settings-panel__input" />
          </CdxField>
          <template v-if="user !== 'real' && user !== 'logged-out'">
            <CdxField>
              <template #label>Watchlist</template>
              <CdxTextInput v-model="watchlistText" class="settings-panel__input" />
            </CdxField>
            <CdxField>
              <template #label>Saved pages</template>
              <CdxTextInput v-model="readingListText" class="settings-panel__input" />
            </CdxField>
            <CdxField>
              <template #label>Edited pages</template>
              <CdxTextInput v-model="editedPagesText" class="settings-panel__input" />
            </CdxField>
          </template>
        </div>
      </CdxTab>
      <CdxTab name="suggestions" label="Suggestions">
        <SuggestionSettingsPanel hide-intro />
      </CdxTab>
      <CdxTab name="other" label="Other settings">
        <div class="user-settings-panel__fields">
          <CdxField is-fieldset>
            <template #label>Highlighted text when unselected</template>
            <CdxRadio v-model="suggestionSettings.highlightStyle" name="highlight-style" input-value="railHighlight">
              Rail + highlighted
            </CdxRadio>
            <CdxRadio v-model="suggestionSettings.highlightStyle" name="highlight-style" input-value="rail">
              Just rail
            </CdxRadio>
          </CdxField>
          <CdxField is-fieldset>
            <template #label>Suggestions icons</template>
            <CdxRadio v-model="suggestionSettings.suggestionIcons" name="suggestion-icons" input-value="lightbulb">
              Lightbulb icon
            </CdxRadio>
            <CdxRadio v-model="suggestionSettings.suggestionIcons" name="suggestion-icons" input-value="contextual">
              Contextual icons V1
            </CdxRadio>
            <div v-if="suggestionSettings.suggestionIcons === 'contextual'" class="user-settings-panel__nested">
              <CdxRadio v-model="suggestionSettings.lightbulbIndicator" name="lightbulb-indicator" :input-value="false">
                Without lightbulb indicator
              </CdxRadio>
              <CdxRadio v-model="suggestionSettings.lightbulbIndicator" name="lightbulb-indicator" :input-value="true">
                With lightbulb indicator
              </CdxRadio>
            </div>
            <CdxRadio v-model="suggestionSettings.suggestionIcons" name="suggestion-icons" input-value="contextualBadge">
              Contextual icons V2
            </CdxRadio>
          </CdxField>
          <CdxField is-fieldset>
            <template #label>Empty state when completed/declined all suggestions</template>
            <CdxRadio v-model="suggestionSettings.allReviewedState" name="all-reviewed-state" input-value="nothing">
              Nothing
            </CdxRadio>
            <CdxRadio v-model="suggestionSettings.allReviewedState" name="all-reviewed-state" input-value="card">
              Card
            </CdxRadio>
            <CdxRadio v-model="suggestionSettings.allReviewedState" name="all-reviewed-state" input-value="toast">
              Toast
            </CdxRadio>
          </CdxField>
          <!-- Minerva: several options (radios). Desktop: a single option (checkbox). -->
          <CdxField v-if="skin === 'mobile'" is-fieldset>
            <template #label>Improve distinction between states</template>
            <CdxRadio v-model="suggestionSettings.sheetProminence" name="sheet-prominence" input-value="nothing">
              Nothing
            </CdxRadio>
            <CdxRadio v-model="suggestionSettings.sheetProminence" name="sheet-prominence" input-value="overlay">
              Overlay when opening a suggestion
            </CdxRadio>
            <CdxRadio v-model="suggestionSettings.sheetProminence" name="sheet-prominence" input-value="proximity">
              Colored bottom sheet
            </CdxRadio>
            <CdxRadio v-model="suggestionSettings.sheetProminence" name="sheet-prominence" input-value="proximityOnly">
              No highlighted text when unselected
            </CdxRadio>
          </CdxField>
          <CdxField v-else is-fieldset>
            <template #label>Improve distinction between states</template>
            <CdxCheckbox v-model="suggestionSettings.desktopNoHighlight">No highlighted text when unselected</CdxCheckbox>
          </CdxField>
          <CdxToggleSwitch
            v-if="canToggleVariant"
            class="user-settings-panel__codex-switch"
            :model-value="usePatchedCodex"
            :disabled="switching"
            @update:model-value="(on: boolean) => setUsePatchedCodex(on, { reopenPopover: false })"
          >
            Show Codex visual changes
          </CdxToggleSwitch>
        </div>
      </CdxTab>
    </CdxTabs>
  </div>
</template>

<style scoped>
.user-settings-panel {
  display: inline-flex;
  align-items: stretch;
  width: 100%;
  max-width: var(--size-2400);
}

.user-settings-panel__fields {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-100);
}

.user-settings-panel__tabs :deep(.cdx-tabs__content) {
  padding-top: var(--spacing-100);
}

/* Content width: stretched, Codex's hidden input sits at the far end instead of over the switch. */
.user-settings-panel__codex-switch {
  align-self: flex-start;
}

.user-settings-panel__nested {
  padding-inline-start: 28px;
}

.user-settings-panel__wiki-field {
  width: var(--size-800);
}

.user-settings-panel .settings-panel__row {
  width: 100%;
}

.user-settings-panel :deep(.cdx-select),
.user-settings-panel :deep(.cdx-text-input) {
  width: 100%;
}
</style>
