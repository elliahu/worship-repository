<script lang="ts">
    import { Play, Pause } from "lucide-svelte";
    import ToolbarButton from "./ToolbarButton.svelte";

    // element to scroll; null scrolls the window
    let { element = null }: { element?: HTMLElement | null } = $props();

    const speeds = [1, 2, 3, 4, 5];
    const PX_PER_SEC_PER_SPEED = 12;

    let playing = $state(false);
    let speed = $state(2);

    $effect(() => {
        if (!playing) return;
        const el = element;
        const pxPerSec = speed * PX_PER_SEC_PER_SPEED;
        let last = performance.now();
        let carry = 0; // browsers drop sub-pixel scrolls, so accumulate fractions
        let frame = requestAnimationFrame(step);

        function step(now: number) {
            carry += ((now - last) / 1000) * pxPerSec;
            last = now;
            const px = Math.floor(carry);
            carry -= px;
            if (px) el ? (el.scrollTop += px) : window.scrollBy(0, px);

            const atEnd = el
                ? el.scrollTop + el.clientHeight >= el.scrollHeight - 1
                : window.scrollY + window.innerHeight >= document.documentElement.scrollHeight - 1;
            if (atEnd) {
                playing = false;
                return;
            }
            frame = requestAnimationFrame(step);
        }
        return () => cancelAnimationFrame(frame);
    });

    function onkeydown(e: KeyboardEvent) {
        if (e.code !== "Space" || e.repeat) return;
        const t = e.target as HTMLElement;
        // leave Space alone where it types text or picks an item in an open menu
        if (t.closest("input, textarea, select, [contenteditable], [role=listbox], [role=menu]")) return;
        e.preventDefault(); // also stops the page jump and a focused button's own Space click
        playing = !playing;
    }
</script>

<svelte:window {onkeydown} />

<div class="flex items-center">
    <ToolbarButton
        label={`${playing ? "Stop" : "Start"} autoscroll (Space)`}
        onclick={() => (playing = !playing)}
    >
        {#if playing}<Pause strokeWidth={1} />{:else}<Play strokeWidth={1} />{/if}
    </ToolbarButton>
    <ToolbarButton
        label="Autoscroll speed"
        onclick={() => (speed = speeds[(speeds.indexOf(speed) + 1) % speeds.length])}
    >
        <span class="text-sm tabular-nums">{speed}×</span>
    </ToolbarButton>
</div>
