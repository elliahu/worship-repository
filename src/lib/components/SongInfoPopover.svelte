<script lang="ts">
    import Info from "@lucide/svelte/icons/info";
    import * as Popover from "$lib/components/ui/popover/index.js";
    import { buttonVariants } from "$lib/components/ui/button/index.js";
    import type { Arrangement, Song } from "$lib/types";

    let { song, arrangement }: { song: Song; arrangement?: Arrangement } = $props();

    const rows = $derived(
        [
            ["CCLI", song.ccli_number],
            ["Copyright", song.copyright],
            ["Last scheduled", song.last_scheduled_at],
            ["Tempo", arrangement?.bpm && `${arrangement.bpm} bpm`],
            ["Meter", arrangement?.meter],
            ["Length", arrangement?.length && `${arrangement.length} s`],
            ["Original key", arrangement?.chord_chart_key],
        ].filter(([, v]) => v),
    );
</script>

<Popover.Root>
    <Popover.Trigger
        class={buttonVariants({ variant: "ghost", size: "icon", class: "size-10 md:size-8" })}
        aria-label="Song details"
        title="Song details"
    >
        <Info />
    </Popover.Trigger>
    <Popover.Content align="start">
        {#each rows as [label, value]}
            <div><span class="font-semibold">{label}:</span> {value}</div>
        {:else}
            <span class="font-light">Nothing to show</span>
        {/each}
    </Popover.Content>
</Popover.Root>
