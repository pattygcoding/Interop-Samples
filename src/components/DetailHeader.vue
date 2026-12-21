<script setup lang="ts">
import { computed } from "vue";
import type { TabId } from "../types";
import { languageTag } from "../store/data";
import { activeSample, currentName, headerTags, pairingOptions, repoFolderName, repoUrl, setFacet, showDocsTab, showOutputTab, showSampleSwitcher, state, switchTab, toggleSidebar } from "../store/session";
import { toggleTheme } from "../store/theme";
import FacetDropdown from "./FacetDropdown.vue";

const title = computed<string>(() => currentName.value || "Select a pairing");

// The repo link reads as a label rather than a URL, and names the folder it points at
// inside the project the data came from.
const repoLabel = computed<string>(() =>
    repoFolderName.value ? "View " + repoFolderName.value + " on GitHub" : "",
);

// The mechanism that joins the two programs, and the systems it runs on.
const bridge = computed<string>(() => activeSample.value?.bridge ?? "");

const platform = computed<string>(() => activeSample.value?.platform ?? "");

// The active tab keeps its filled look; the others stay muted.  A tab the pairing
// cannot show is not rendered at all (a sample whose README has no expected-output
// block has no third tab).
function tabClass(tab: TabId): string {
    return "px-4 py-1.5 rounded text-sm font-medium transition " +
        (state.tab === tab ? "bg-mint-400 text-on-accent" : "text-fg-muted hover:text-fg");
}
</script>

<template>
    <!-- `relative z-30` matters: `backdrop-blur` makes the header a stacking context,
         so without a z-index of its own the header (and the file switcher's menu
         inside it) would be painted before the later <main> sibling and the menu
         would disappear behind the code panel.  30 keeps it under the mobile drawer
         (50) and its scrim (40), which have to cover the header. -->
    <header class="relative z-30 bg-ink-900/80 backdrop-blur border-b border-line/5 px-4 sm:px-5 py-4 flex flex-wrap gap-3 justify-between items-center">
        <div class="flex items-start gap-3 min-w-0">
            <button type="button" @click="toggleSidebar()"
                    aria-label="Toggle navigation" :aria-expanded="state.sidebarOpen" aria-controls="sidebar"
                    class="lg:hidden shrink-0 mt-0.5 flex items-center justify-center w-9 h-9 rounded-md bg-ink-950 border border-line/10 text-fg-muted hover:text-accent hover:border-accent/40 transition">
                <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 6l16 0" /> <path d="M4 12l16 0" /> <path d="M4 18l16 0" /></svg>
            </button>
            <div class="min-w-0">
                <p class="micro text-fg-dim">Interop sample</p>
                <h2 class="mt-1.5 text-lg font-semibold tracking-tight truncate text-fg-strong">{{ title }}</h2>
                <!-- The pairing itself, named the way the panel draws it: the host
                     language first, the guest after it. -->
                <p v-if="activeSample" class="mt-0.5 text-xs text-fg-soft truncate">
                    <span class="text-fg-strong">{{ activeSample.host.name }}</span>
                    <span class="text-fg-dim"> + </span>
                    <span class="text-guest-300">{{ activeSample.guest.name }}</span>
                </p>
                <p class="mt-1 text-[11px] text-fg-muted font-mono truncate">{{ activeSample?.folder ?? "" }}</p>
                <!-- The mechanism that joins the two programs, and the systems it runs on. -->
                <p v-if="bridge" class="mt-1 text-[11px] text-fg-dim truncate" :title="bridge">
                    {{ bridge }}<template v-if="platform"> &middot; {{ platform }}</template>
                </p>
                <a v-if="repoUrl" :href="repoUrl" :title="repoUrl" target="_blank" rel="noopener"
                   class="mt-1.5 inline-flex items-center gap-1.5 max-w-full text-[11px] font-mono text-fg-dim hover:text-accent transition">
                    <span class="shrink-0 flex" aria-hidden="true">
                        <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 19c-4.3 1.4 -4.3 -2.5 -6 -3m12 5v-3.5c0 -1 .1 -1.4 -.5 -2c2.8 -.3 5.5 -1.4 5.5 -6a4.6 4.6 0 0 0 -1.3 -3.2a4.2 4.2 0 0 0 -.1 -3.2s-1.1 -.3 -3.5 1.3a12.3 12.3 0 0 0 -6.2 0c-2.4 -1.6 -3.5 -1.3 -3.5 -1.3a4.2 4.2 0 0 0 -.1 3.2a4.6 4.6 0 0 0 -1.3 3.2c0 4.6 2.7 5.7 5.5 6c-.6 .6 -.6 1.2 -.5 2v3.5" /></svg>
                    </span>
                    <span class="truncate min-w-0">{{ repoLabel }}</span>
                </a>
                <!-- The blue file-extension tags: a sample shows host then guest, a
                     language shows every guest it hosts, so R visibly pairs with the
                     R language entry. -->
                <div v-if="headerTags.length" class="mt-2 flex flex-wrap gap-1.5">
                    <span v-for="name in headerTags" :key="name.id" class="lang-tag" :title="name.name">{{ languageTag(name.name) }}</span>
                </div>
            </div>
        </div>
        <div class="flex flex-wrap items-center gap-3">
            <!-- A host offers several pairings, so this moves between them: the two code
                 columns and the Docs and Expected Output tabs all describe the pairing
                 named in the address. -->
            <div v-if="showSampleSwitcher" class="flex w-full sm:w-auto sm:min-w-[15rem] items-center gap-2">
                <p class="micro text-fg-dim shrink-0">Pairing</p>
                <FacetDropdown id="sample" :options="pairingOptions" @pick="setFacet('sample', $event)" />
            </div>
            <div class="flex space-x-1 bg-ink-900 border border-line/5 p-1 rounded-md">
                <button type="button" @click="switchTab('code')" :class="tabClass('code')">Source Code</button>
                <button v-if="showDocsTab" type="button" @click="switchTab('docs')" :class="tabClass('docs')">Docs</button>
                <button v-if="showOutputTab" type="button" @click="switchTab('output')" :class="tabClass('output')">Expected Output</button>
            </div>
            <button type="button" @click="toggleTheme()" title="Switch colour theme" aria-label="Switch colour theme"
                    class="flex items-center justify-center w-9 h-9 rounded-md bg-ink-950 border border-line/10 text-fg-muted hover:text-accent hover:border-accent/40 transition">
                <span class="theme-icon-sun flex" aria-hidden="true">
                    <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M8 12a4 4 0 1 0 8 0a4 4 0 1 0 -8 0" /> <path d="M3 12h1m8 -9v1m8 8h1m-9 8v1m-6.4 -15.4l.7 .7m12.1 -.7l-.7 .7m0 11.4l.7 .7m-12.1 -.7l-.7 .7" /></svg>
                </span>
                <span class="theme-icon-moon flex" aria-hidden="true">
                    <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3c.132 0 .263 0 .393 0a7.5 7.5 0 0 0 7.92 12.446a9 9 0 1 1 -8.313 -12.454l0 .008" /></svg>
                </span>
            </button>
        </div>
    </header>
</template>
