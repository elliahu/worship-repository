<script lang="ts">
    import { getSongDetail } from "$lib/api";

    import * as Alert from "$lib/components/ui/alert";
    import AlertCircleIcon from "@lucide/svelte/icons/alert-circle";
    import type { Song } from "$lib/types";
    import SongArrangementSelector from "$lib/components/SongArrangementSelector.svelte";
    import SongKeySelector from "$lib/components/SongKeySelector.svelte";
    import SongInfoPopover from "$lib/components/SongInfoPopover.svelte";
    import SongAttachments from "$lib/components/SongAttachments.svelte";
    import SongDetailSkeleton from "$lib/components/SongDetailSkeleton.svelte";
    import ChordSheet from "$lib/components/ChordSheet.svelte";
    import { page } from "$app/state";
    import { goto } from "$app/navigation";
    import { getSemitoneDifference } from "$lib/chordParser";

    // Id is required
    // preferedArrangement - if provided, displays this arrangement as default
    // eng - if provided, preferedArrangement is overriden to prefer english arrangements
    // key - is preferred key of the arrangement (if the arrangement have the key, it gets preselected, otherwise it selects default key)

    const id = $derived(page.params.id);
    let preferedArrangement = $derived(page.params.arrangement);
    const eng = $derived.by(() => page.url.searchParams.get("eng") === "true");
    const key = $derived.by(() => page.url.searchParams.get("key"));

    let song = $state<Song | null>(null);
    let loading = $state(true);
    let error = $state<string | null>(null);
    let selectedArrangement = $state<string | undefined>(undefined);
    let selectedKey = $state<string | undefined>(undefined);

    $effect(() => {
        async function loadSong() {
            loading = true;
            error = null;
            try {
                const result = await getSongDetail({ id: id! });
                song = result;

                // Select arrangement
                if (eng) {
                    let engArrangement = song.arrangements?.find(
                        (a) =>
                            a.name?.toLocaleLowerCase().includes("anglicky") ||
                            a.name?.toLocaleLowerCase().includes("english"),
                    );
                    if (engArrangement) {
                        preferedArrangement = engArrangement.id;
                    }
                }

                const arrangementExists = song.arrangements?.some(
                    (a) => a.id === preferedArrangement,
                );

                selectedArrangement = arrangementExists
                    ? preferedArrangement
                    : song.arrangements?.[0]?.id;

            } catch (e) {
                console.error(e);
                error = "Failed to load song.";
            } finally {
                loading = false;
            }
        }
        loadSong();
    });

    $effect(() => {
        if (!song || !selectedArrangement) return;

        const arrangement = song.arrangements?.find(
            (a) => a.id === selectedArrangement,
        );

        if (!arrangement?.keys?.length) {
            selectedKey = undefined;
            return;
        }

        // preserve current key if still valid
        const exists = arrangement.keys.some(
            (k) => k.id === selectedKey,
        );

        if (!exists) {
            selectedKey = arrangement.keys[0].id;
        }
    });

    // This updates url when arrangement is selected in a dropdown or key is selected in a dropdown
    $effect(() => {
        if (!selectedArrangement || !id) return;

        const params = new URLSearchParams();

        if (eng) {
            params.set("eng", "true");
        }

        if (selectedKey) {
            params.set("key", selectedKey);
        }

        const query = params.toString();
        const url =
            `/songs/${id}/${selectedArrangement}` +
            (query ? `?${query}` : "");

        goto(url, {
            replaceState: true,
            noScroll: true,
            keepFocus: true,
            invalidateAll: false,
        });
    });
</script>

{#if loading}
    <SongDetailSkeleton />
{:else if error}
    <Alert.Root variant="destructive" class="my-10">
        <AlertCircleIcon />
        <Alert.Title>{error}</Alert.Title>
    </Alert.Root>
{:else if song}
    {@const s = song}
    {@const selectedArr = song.arrangements?.find((a) => a.id === selectedArrangement)}
    {@const selectKey = selectedArr?.keys?.find((k) => k.id === selectedKey)}
    {@const originalKey = selectedArr?.chord_chart_key}

    <ChordSheet
        title={song.title ?? "Untitled song"}
        author={song.author}
        songInput={selectedArr?.chord_chart ?? ""}
        lyricsOnly={selectedArr?.lyrics ?? ""}
        sections={selectedArr?.sections?.sections}
        sequence={selectedArr?.sequence_full}
        bpm={selectedArr?.bpm}
        meter={selectedArr?.meter}
        {originalKey}
        transposedSemitones={originalKey && selectKey?.starting_key
            ? getSemitoneDifference(originalKey, selectKey.starting_key)
            : 0}
    >
        {#snippet controls()}
            {#if s.arrangements?.length}
                <SongArrangementSelector
                    arrangements={s.arrangements}
                    bind:value={selectedArrangement}
                />
                <SongKeySelector keys={selectedArr?.keys ?? []} bind:value={selectedKey} />
            {/if}
        {/snippet}
        {#snippet extras()}
            <SongInfoPopover song={s} arrangement={selectedArr} />
            {#if selectedArr?.attachments?.length}
                <SongAttachments attachments={selectedArr.attachments} />
            {/if}
        {/snippet}
    </ChordSheet>
{/if}
