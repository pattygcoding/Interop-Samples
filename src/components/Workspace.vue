<script setup lang="ts">
import { computed } from "vue";
import type { TabId } from "../types";
import { DATA, hasData, languageTag } from "../store/data";
import { activeSample, currentName, headerTags, metaLine, outputText, pairingOptions, repoFolderName, repoUrl, setFacet, showDocsTab, showOutputTab, showSampleSwitcher, state, switchTab, toggleSidebar } from "../store/session";
import DocsView from "./DocsView.vue";
import EmptyState from "./EmptyState.vue";
import FacetDropdown from "./FacetDropdown.vue";
import OutputView from "./OutputView.vue";
import SourceView from "./SourceView.vue";

const languageCount = DATA?.meta?.languageCount || DATA?.languages?.length || 0;
const sampleCount = DATA?.meta?.sampleCount || DATA?.samples?.length || 0;
const bridgeCount = DATA?.meta?.bridgeCount || new Set((DATA?.samples ?? []).map((sample) => sample.bridgeFamily.id)).size;
const outputCount = DATA?.meta?.outputCount || 0;

const siteDescription = `Each sample pairs a host program with a guest program in another language and shows how the two call each other. ${languageCount} host languages, ${sampleCount} samples, ${bridgeCount} bridge families, and ${outputCount} recorded outputs.`;

const title = computed<string>(() => currentName.value || "Select a pairing");

const repoLabel = computed<string>(() =>
    repoFolderName.value ? "View " + repoFolderName.value + " on GitHub" : "",
);

const bridge = computed<string>(() => activeSample.value?.bridge ?? "");

const platform = computed<string>(() => activeSample.value?.platform ?? "");

const outputPreview = computed<string>(() => {
    const text = outputText.value.trim();
    if (!text) {
        return "";
    }
    const preview = text.split("\n").slice(0, 2).join("\n");
    return preview.length > 160 ? preview.slice(0, 157) + "..." : preview;
});

function tabClass(tab: TabId): string {
    return "rounded px-2.5 py-1.5 text-xs font-medium transition " +
        (state.tab === tab ? "bg-mint-400 text-on-accent" : "text-fg-muted hover:text-fg");
}
</script>

<template>
    <div class="flex min-h-0 min-w-0 flex-1 flex-col overflow-hidden">
        <header class="hidden shrink-0 items-end justify-between gap-5 border-b border-line/10 px-5 pb-4 pt-4 lg:flex">
            <div class="min-w-0">
                <h1 class="text-[27px] font-semibold leading-none tracking-[-0.03em] text-fg-strong">Interop Samples</h1>
                <p class="mt-2 max-w-[66ch] text-xs leading-relaxed text-fg-muted">{{ siteDescription }}</p>
            </div>
            <div v-if="showSampleSwitcher" class="flex shrink-0 items-center gap-2 sm:min-w-[15rem]">
                <p class="micro shrink-0 text-fg-dim">Pairing</p>
                <FacetDropdown id="sample" :options="pairingOptions" @pick="setFacet('sample', $event)" />
            </div>
        </header>

        <div class="flex min-h-0 flex-1 flex-col overflow-hidden lg:flex-row">
            <main class="flex min-h-0 min-w-0 flex-1 flex-col overflow-y-auto px-3.5 py-3.5 pb-5 lg:overflow-hidden lg:px-4 lg:pb-4 lg:pt-4">
                <template v-if="hasData">
                    <section class="mb-3 lg:hidden">
                        <h1 class="text-[25px] font-semibold leading-[1.05] tracking-[-0.03em] text-fg-strong">Interop Samples</h1>
                        <p class="mt-1.5 text-xs leading-relaxed text-fg-soft">{{ siteDescription }}</p>
                        <p class="micro mt-1.5 whitespace-pre-line text-fg-dim">{{ metaLine }}</p>
                    </section>

                    <!-- Mobile summary card: the selected pairing and a short preview of
                         the output the sample's README records. -->
                    <section class="mb-3 rounded-lg border border-line/10 bg-ink-900 lg:hidden">
                        <div class="flex items-start justify-between gap-3 border-b border-line/10 px-3 py-2.5">
                            <div class="min-w-0">
                                <span class="micro text-fg-dim">Pairing</span>
                                <h2 class="mt-0.5 truncate text-[15px] font-semibold leading-tight tracking-[-0.015em] text-fg-strong">{{ activeSample?.name ?? title }}</h2>
                            </div>
                        </div>
                        <div class="space-y-1.5 px-3 py-2.5 text-xs">
                            <div class="flex items-center gap-2">
                                <span class="micro w-[4.25rem] shrink-0 text-fg-dim">Host</span>
                                <span class="flex min-w-0 items-center gap-1.5">
                                    <span class="truncate font-medium text-fg-strong">{{ activeSample?.host.name ?? "" }}</span>
                                    <span v-if="activeSample" class="lang-tag shrink-0" :title="activeSample.host.name">{{ languageTag(activeSample.host.name) }}</span>
                                </span>
                            </div>
                            <div class="flex items-center gap-2">
                                <span class="micro w-[4.25rem] shrink-0 text-fg-dim">Guest</span>
                                <span class="flex min-w-0 items-center gap-1.5">
                                    <span class="truncate text-guest-300">{{ activeSample?.guestLabel || activeSample?.guest.name || "" }}</span>
                                    <span v-if="activeSample" class="lang-tag shrink-0" :title="activeSample.guest.name">{{ languageTag(activeSample.guest.name) }}</span>
                                </span>
                            </div>
                            <div class="flex items-start gap-2">
                                <span class="micro w-[4.25rem] shrink-0 pt-0.5 text-fg-dim">Bridge</span>
                                <span class="min-w-0 text-fg-soft">{{ bridge }}</span>
                            </div>
                            <div class="flex items-center gap-2">
                                <span class="micro w-[4.25rem] shrink-0 text-fg-dim">Platform</span>
                                <span class="text-fg-soft">{{ platform || "Any" }}</span>
                            </div>
                        </div>
                        <div v-if="showOutputTab" class="border-t border-line/10 px-3 py-2.5">
                            <span class="micro text-fg-dim">Expected output</span>
                            <pre class="mt-1.5 max-h-[54px] overflow-hidden whitespace-pre rounded-md border border-line/10 bg-ink-850 px-2.5 py-2 font-mono text-[11px] leading-relaxed text-accent/90"><code>{{ outputPreview }}</code></pre>
                        </div>
                    </section>

                    <section class="mb-3 lg:hidden">
                        <div class="flex items-end justify-between gap-2">
                            <div class="min-w-0">
                                <span class="micro text-fg-dim">Selected implementation</span>
                                <h2 class="mt-0.5 text-[17px] font-semibold leading-tight tracking-[-0.02em] text-fg-strong">{{ title }}</h2>
                                <div v-if="activeSample?.folder" class="mt-1 break-all font-mono text-[10px] text-fg-muted">{{ activeSample.folder }}</div>
                                <a v-if="repoUrl" :href="repoUrl" :title="repoUrl" target="_blank" rel="noopener"
                                   class="mt-1 inline-block text-[11px] text-accent hover:underline">{{ repoLabel }}</a>
                                <div v-if="headerTags.length" class="mt-1.5 flex flex-wrap gap-1.5">
                                    <span v-for="name in headerTags" :key="name.id" class="lang-tag" :title="name.name">{{ languageTag(name.name) }}</span>
                                </div>
                            </div>
                            <a v-if="repoUrl" :href="repoUrl" target="_blank" rel="noopener" aria-label="View on GitHub"
                               class="flex h-11 w-11 shrink-0 items-center justify-center rounded-md border border-line/10 bg-ink-900 text-fg-muted hover:border-accent/40 hover:text-accent">
                                <svg class="h-4 w-4" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M9 19c-4.3 1.4 -4.3 -2.5 -6 -3m12 5v-3.5c0 -1 .1 -1.4 -.5 -2c2.8 -.3 5.5 -1.4 5.5 -6a4.6 4.6 0 0 0 -1.3 -3.2a4.2 4.2 0 0 0 -.1 -3.2s-1.1 -.3 -3.5 1.3a12.3 12.3 0 0 0 -6.2 0c-2.4 -1.6 -3.5 -1.3 -3.5 -1.3a4.2 4.2 0 0 0 -.1 3.2a4.6 4.6 0 0 0 -1.3 3.2c0 4.6 2.7 5.7 5.5 6c-.6 .6 -.6 1.2 -.5 2v3.5" /></svg>
                            </a>
                        </div>
                        <div v-if="showSampleSwitcher" class="mt-2.5 flex items-center gap-2">
                            <p class="micro w-[4.25rem] shrink-0 text-fg-dim">Pairing</p>
                            <FacetDropdown id="sample" :options="pairingOptions" @pick="setFacet('sample', $event)" />
                        </div>
                        <div class="mt-2.5 flex gap-1 rounded-md border border-line/10 bg-ink-950 p-1">
                            <button type="button" @click="switchTab('code')" :class="[tabClass('code'), 'min-h-11 flex-1']">Source Code</button>
                            <button v-if="showDocsTab" type="button" @click="switchTab('docs')" :class="[tabClass('docs'), 'min-h-11 flex-1']">Docs</button>
                            <button v-if="showOutputTab" type="button" @click="switchTab('output')" :class="[tabClass('output'), 'min-h-11 flex-1']">Expected Output</button>
                        </div>
                    </section>

                    <section class="flex min-h-[420px] min-w-0 flex-col rounded-lg border border-line/10 bg-ink-900 p-3 lg:hidden">
                        <SourceView v-if="state.tab === 'code'" />
                        <DocsView v-else-if="state.tab === 'docs'" />
                        <OutputView v-else />
                    </section>

                    <section class="hidden min-h-0 flex-1 flex-col overflow-hidden rounded-lg border border-line/10 bg-ink-900 lg:flex">
                        <div class="shrink-0 border-b border-line/10 px-3.5 py-3">
                            <div class="flex items-start justify-between gap-3">
                                <div class="min-w-0">
                                    <span class="micro text-fg-dim">Selected implementation</span>
                                    <h2 class="mt-0.5 text-[17px] font-semibold leading-tight tracking-[-0.015em] text-fg-strong">{{ title }}</h2>
                                    <div v-if="activeSample?.folder" class="mt-0.5 break-all font-mono text-[10px] text-fg-muted">
                                        {{ activeSample.folder }}
                                        <span v-if="repoUrl"> · <a :href="repoUrl" :title="repoUrl" target="_blank" rel="noopener" class="text-accent hover:underline">{{ repoLabel }}</a></span>
                                    </div>
                                    <div v-if="headerTags.length" class="mt-1.5 flex flex-wrap gap-1.5">
                                        <span v-for="name in headerTags" :key="name.id" class="lang-tag" :title="name.name">{{ languageTag(name.name) }}</span>
                                    </div>
                                </div>
                                <span class="micro shrink-0 text-fg-dim">{{ activeSample?.bridgeFamily.name ?? "" }}</span>
                            </div>
                            <div class="mt-3 flex flex-wrap gap-1 rounded-md border border-line/10 bg-ink-950 p-1">
                                <button type="button" @click="switchTab('code')" :class="tabClass('code')">Source Code</button>
                                <button v-if="showDocsTab" type="button" @click="switchTab('docs')" :class="tabClass('docs')">Docs</button>
                                <button v-if="showOutputTab" type="button" @click="switchTab('output')" :class="tabClass('output')">Expected Output</button>
                            </div>
                        </div>
                        <div class="flex min-h-0 flex-1 flex-col p-3">
                            <SourceView v-if="state.tab === 'code'" />
                            <DocsView v-else-if="state.tab === 'docs'" />
                            <OutputView v-else />
                        </div>
                    </section>
                </template>
                <EmptyState v-else />
            </main>

            <aside class="hidden w-[346px] shrink-0 flex-col gap-4 overflow-y-auto px-4 pb-4 pt-4 lg:flex">
                <section class="rounded-lg border border-line/10 bg-ink-900">
                    <div class="border-b border-line/10 px-3.5 py-3">
                        <span class="micro text-fg-dim">Pairing</span>
                        <h2 class="mt-0.5 text-[15px] font-semibold leading-tight tracking-[-0.015em] text-fg-strong">{{ activeSample?.name ?? "No pairing selected" }}</h2>
                    </div>
                    <div class="space-y-2.5 px-3.5 py-3 text-xs">
                        <div>
                            <span class="micro text-fg-dim">Host</span>
                            <div class="mt-0.5 flex items-center gap-2">
                                <span class="font-medium text-fg-strong">{{ activeSample?.host.name ?? "" }}</span>
                                <span v-if="activeSample" class="lang-tag" :title="activeSample.host.name">{{ languageTag(activeSample.host.name) }}</span>
                            </div>
                        </div>
                        <div>
                            <span class="micro text-fg-dim">Guest</span>
                            <div class="mt-0.5 flex items-center gap-2">
                                <span class="text-guest-300">{{ activeSample?.guestLabel || activeSample?.guest.name || "" }}</span>
                                <span v-if="activeSample" class="lang-tag" :title="activeSample.guest.name">{{ languageTag(activeSample.guest.name) }}</span>
                            </div>
                        </div>
                        <div>
                            <span class="micro text-fg-dim">Bridge</span>
                            <p class="mt-0.5 leading-relaxed text-fg-soft">{{ bridge }}</p>
                            <p v-if="activeSample" class="mt-1 flex items-center gap-1.5 text-fg-muted">
                                <span class="micro rounded border border-accent/30 px-1 py-0.5 text-accent/90">{{ activeSample.bridgeFamily.tag }}</span>
                                <span>{{ activeSample.bridgeFamily.name }}</span>
                            </p>
                        </div>
                        <div>
                            <span class="micro text-fg-dim">Platform</span>
                            <p class="mt-0.5 text-fg-soft">{{ platform || "Any" }}</p>
                        </div>
                    </div>
                </section>
                <section v-if="showOutputTab" class="rounded-lg border border-line/10 bg-ink-900">
                    <div class="flex items-start justify-between gap-3 border-b border-line/10 px-3.5 py-3">
                        <div class="min-w-0">
                            <span class="micro text-fg-dim">Recorded output</span>
                            <h2 class="mt-0.5 truncate text-[15px] font-semibold leading-tight tracking-[-0.015em] text-fg-strong">{{ activeSample?.name ?? "Expected output" }}</h2>
                        </div>
                        <span class="micro shrink-0 text-fg-dim">Expected output</span>
                    </div>
                    <pre class="max-h-[220px] overflow-auto whitespace-pre rounded-b-lg bg-ink-850 px-3.5 py-3 font-mono text-[11px] leading-relaxed text-accent/90"><code>{{ outputText }}</code></pre>
                </section>
            </aside>
        </div>

        <footer class="flex h-[68px] shrink-0 items-center gap-2 border-t border-line/10 bg-ink-900 px-3 lg:hidden">
            <button type="button" @click="toggleSidebar()"
                    class="flex h-12 min-w-0 flex-1 items-center justify-center rounded-md bg-mint-400 px-2 text-center text-[11px] font-semibold leading-tight text-on-accent transition hover:bg-mint-500">
                Browse {{ languageCount }} languages · {{ sampleCount }} samples
            </button>
            <button v-if="showOutputTab" type="button" @click="switchTab('output')" title="Open the expected output"
                    class="flex h-12 shrink-0 items-center justify-center rounded-md border border-line/10 bg-ink-950 px-2.5 text-xs font-medium text-fg-soft transition hover:border-accent/40 hover:text-accent">
                Expected output
            </button>
        </footer>
    </div>
</template>
