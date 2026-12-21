<script lang="ts">
    import type { Snippet } from "svelte";
    import { onMount } from "svelte";
    import {
        Info,
        Maximize,
        Minimize,
        Printer,
        FileMusic,
        File,
    } from "lucide-svelte";
    import { parseChordSheet, transposeChordSheet } from "$lib/chordParser";
    import * as Alert from "$lib/components/ui/alert/index.js";
    import type { ArrangementSection, SequenceElement } from "$lib/types";
    import SongHeader from "./SongHeader.svelte";
    import SongSections from "./SongSections.svelte";
    import SongFormatSelector from "./SongFormatSelector.svelte";
    import Transposer from "./Transposer.svelte";
    import ToolbarButton from "./ToolbarButton.svelte";
    import ToolbarDivider from "./ToolbarDivider.svelte";
    import AutoScroll from "./AutoScroll.svelte";

    // Esc leaves fullscreen, F toggles it, H toggles chords
    onMount(() => {
        const handler = (e: KeyboardEvent) => {
            if (e.key === "Escape") isFullscreen = false;
            if (e.repeat || e.ctrlKey || e.metaKey || e.altKey) return;
            if (
                (e.target as HTMLElement).closest(
                    "input, textarea, select, [contenteditable]",
                )
            )
                return;
            const key = e.key.toLowerCase();
            if (key === "f") isFullscreen = !isFullscreen;
            if (key === "h") showChords = !showChords;
        };

        window.addEventListener("keydown", handler);
        return () => window.removeEventListener("keydown", handler);
    });

    let {
        title,
        author,
        songInput,
        lyricsOnly,
        transposedSemitones,
        sections = [],
        sequence = [],
        showChords = $bindable(true),
        controls,
    }: {
        title: string;
        author?: string;
        songInput: string;
        lyricsOnly: string;
        transposedSemitones: number;
        sections?: ArrangementSection[];
        sequence?: SequenceElement[];
        showChords?: boolean;
        // song-specific toolbar items (arrangement, key, info, attachments)
        controls?: Snippet;
    } = $props();

    let parsedLines = $derived(
        transposeChordSheet(parseChordSheet(songInput), transposedSemitones),
    );

    const formatOptions = $derived([
        { label: "Format", value: "pretty" },
        { label: "Don't format", value: "raw" },
        ...(sections.length ? [{ label: "Sections", value: "sections" }] : []),
    ]);

    let selectedFormat = $state("pretty");
    let isFullscreen = $state(false);
    let card = $state<HTMLElement | null>(null);
</script>

<div
    bind:this={card}
    class={`print-content w-full p-4 md:p-6 bg-card text-card-foreground rounded-xl shadow-sm border border-border font-sans transition-all duration-200
    ${
        isFullscreen
            ? "fixed inset-0 z-50 w-screen h-screen overflow-auto rounded-none"
            : ""
    }
    print:shadow-none print:border-none print:p-0 print:bg-white print:text-black`}
>
    <SongHeader {title} {author} />

    <div
        class="flex flex-wrap items-center gap-1 mb-6 p-1 rounded-lg border border-border bg-muted/50 sticky top-0 backdrop-blur-sm z-10 print:hidden"
    >
        {#if controls}
            {@render controls()}
            <ToolbarDivider />
        {/if}

        <SongFormatSelector
            options={formatOptions}
            bind:value={selectedFormat}
        />

        <ToolbarDivider />

        <Transposer bind:value={transposedSemitones} />

        <ToolbarDivider />

        <ToolbarButton
            label={`${showChords ? "Hide" : "Show"} chords (H)`}
            onclick={() => (showChords = !showChords)}
        >
            {#if showChords}<FileMusic strokeWidth={1} />{:else}<File
                    strokeWidth={1}
                />{/if}
        </ToolbarButton>
        <ToolbarDivider />

        <AutoScroll element={isFullscreen ? card : null} />

        <ToolbarDivider />

        <ToolbarButton
            label={`${isFullscreen ? "Minimize" : "Go fullscreen"} (F)`}
            onclick={() => (isFullscreen = !isFullscreen)}
        >
            {#if isFullscreen}<Minimize strokeWidth={1} />{:else}<Maximize
                    strokeWidth={1}
                />{/if}
        </ToolbarButton>
        <ToolbarButton label="Print this" onclick={() => window.print()}>
            <Printer strokeWidth={1} />
        </ToolbarButton>
    </div>

    {#if selectedFormat === "sections"}
        <SongSections {sections} {sequence} />
    {:else if !songInput}
        <p class="text-muted-foreground">
            No chord chart for this arrangement.
        </p>
    {:else if selectedFormat === "pretty"}
        <div class="print-area mt-8">
            {#each parsedLines as line}
                {#if line.type === "empty"}
                    <div class="h-6"></div>
                {:else if line.type === "header"}
                    <h3
                        class="font-bold text-lg text-muted-foreground mt-6 mb-2 uppercase tracking-wide border-b border-border/50 pb-1 print:text-black print:border-black/20"
                    >
                        {line.raw}
                    </h3>
                {:else}
                    <div
                        class="flex flex-wrap items-end mb-2 leading-snug relative print:break-inside-avoid"
                    >
                        {#each line.chunks as chunk}
                            <div class="flex flex-col whitespace-pre-wrap">
                                {#if showChords}
                                    <span
                                        class="font-bold text-sm text-primary select-none mb-0.5 min-h-[1.25rem] print:text-black"
                                        class:invisible={!chunk.chord}
                                    >
                                        {chunk.chord || "X"}
                                    </span>
                                {/if}
                                <span
                                    class="text-foreground text-base font-light print:text-black"
                                >
                                    {chunk.lyrics}
                                </span>
                            </div>
                        {/each}
                    </div>
                {/if}
            {/each}
        </div>
    {:else if showChords}
        <pre>{songInput}</pre>
    {:else}
        <pre>{lyricsOnly}</pre>
    {/if}
</div>

<style>
    @media print {
        /* 1. Hide everything in the body */
        :global(body *) {
            visibility: hidden;
        }

        /* 2. Show the component and its children only */
        :global(.print-content),
        :global(.print-content *) {
            visibility: visible;
        }

        /* 3. Position the component at the top-left of the printed page */
        :global(.print-content) {
            position: absolute;
            left: 0;
            top: 0;
            width: 100%;
            margin: 0;
            padding: 0;
        }
    }
</style>
