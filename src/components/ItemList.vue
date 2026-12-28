<script setup lang="ts">
import { computed } from "vue";
import { firstSampleIdForLanguage, isPortable } from "../store/data";
import type { Language, Sample } from "../types";
import { activeSample, listMessage, selectLanguage, selectPairing, state, stateUrl, visibleCount, visibleLanguages, visibleSamples } from "../store/session";

// The directory groups its rows under a heading with the count beside it.  The data
// carries a bridge family per sample, so Samples mode groups by that; languages have
// no category field of their own, so they sit under one host-language heading.
const sampleGroups = computed<{ name: string; items: Sample[] }[]>(() => {
    if (state.sortMode === "alpha") {
        return [{ name: "", items: [...visibleSamples.value].sort((a, b) => a.name.localeCompare(b.name)) }];
    }
    const byFamily: Record<string, Sample[]> = {};
    for (const item of visibleSamples.value) {
        const name = item.bridgeFamily?.name || "Other";
        (byFamily[name] ??= []).push(item);
    }
    return Object.keys(byFamily)
        .sort((a, b) => byFamily[b].length - byFamily[a].length || a.localeCompare(b))
        .map((name) => ({ name, items: byFamily[name] }));
});

const languageGroups = computed<{ name: string; items: Language[] }[]>(() => {
    if (!visibleLanguages.value.length) {
        return [];
    }
    return [{
        name: state.sortMode === "alpha" ? "" : "Host languages",
        items: [...visibleLanguages.value].sort((a, b) => a.name.localeCompare(b.name)),
    }];
});

// The list is real links, so every row can be copied, bookmarked or opened in a new
// tab; a plain left click stays in the page.  A language row links to the first pairing
// that host offers, because no address in the dashboard ever names a language on its
// own - the row is a way into the pairings, not a page of its own.
function onSelectLanguage(event: MouseEvent, id: string): void {
    if (event.button !== 0 || event.metaKey || event.ctrlKey || event.shiftKey || event.altKey) {
        return;
    }
    event.preventDefault();
    selectLanguage(id);
}

function onSelectPairing(event: MouseEvent, id: string): void {
    if (event.button !== 0 || event.metaKey || event.ctrlKey || event.shiftKey || event.altKey) {
        return;
    }
    event.preventDefault();
    selectPairing(id);
}

function rowClass(selected: boolean): string {
    return "flex min-h-11 w-full items-center justify-between gap-2 rounded-md px-2.5 py-1.5 text-left text-[13px] font-medium transition lg:min-h-0 focus-visible:outline focus-visible:outline-1 focus-visible:outline-accent " +
        (selected
            ? "bg-accent/10 text-accent"
            : "text-fg-soft hover:bg-line/5 hover:text-fg");
}
</script>

<template>
    <nav class="min-h-0 flex-1 overflow-y-auto px-1.5 pb-3" aria-label="Directory">
        <p v-if="!visibleCount" class="micro px-3 py-2 text-fg-dim">{{ listMessage }}</p>
        <template v-else-if="state.mode === 'languages'">
            <template v-for="group in languageGroups" :key="group.name">
                <div v-if="group.name" class="flex items-baseline justify-between px-2.5 pb-1 pt-3 text-[10px] leading-4 text-fg-dim">
                    <span class="font-medium text-fg-muted">{{ group.name }}</span>
                    <span class="tabular-nums">{{ group.items.length }}</span>
                </div>
                <a v-for="item in group.items" :key="item.id"
                   :href="stateUrl(firstSampleIdForLanguage(item.id) ?? item.id, state.tab)"
                   :aria-current="item.id === activeSample?.host.id ? 'page' : undefined"
                   :class="rowClass(item.id === activeSample?.host.id)" @click="onSelectLanguage($event, item.id)">
                    <span class="truncate">{{ item.name }}</span>
                    <span class="flex shrink-0 items-center gap-1">
                        <span class="micro rounded border border-line/10 px-1.5 py-0.5 text-fg-dim"
                              :title="item.sampleCount + ' interop sample(s)'">{{ item.sampleCount }} samples</span>
                        <span class="lang-tag" :title="item.name + ' source'">{{ item.extension }}</span>
                    </span>
                </a>
            </template>
        </template>
        <template v-else>
            <template v-for="group in sampleGroups" :key="group.name">
                <div v-if="group.name" class="flex items-baseline justify-between px-2.5 pb-1 pt-3 text-[10px] leading-4 text-fg-dim">
                    <span class="font-medium text-fg-muted">{{ group.name }}</span>
                    <span class="tabular-nums">{{ group.items.length }}</span>
                </div>
                <a v-for="item in group.items" :key="item.id"
                   :href="stateUrl(item.id, state.tab)"
                   :aria-current="item.id === state.sampleId ? 'page' : undefined"
                   :class="rowClass(item.id === state.sampleId)" @click="onSelectPairing($event, item.id)">
                    <span class="w-1/2 shrink-0 truncate" :title="item.host.name">{{ item.host.name }}</span>
                    <span class="flex w-1/2 min-w-0 items-center gap-2">
                        <span class="min-w-0 flex-1 truncate" :title="item.guestLabel || item.guest.name">{{ item.guest.name }}</span>
                        <span class="micro shrink-0 rounded border px-1 py-0.5 tracking-normal"
                              :class="isPortable(item.platform)
                                  ? 'border-line/15 text-fg-dim'
                                  : 'border-accent/40 text-accent/90'"
                              :title="item.bridgeFamily.name + (item.platform ? ' · ' + item.platform : '')">
                            {{ item.bridgeFamily.tag }}
                        </span>
                    </span>
                </a>
            </template>
        </template>
    </nav>
</template>
