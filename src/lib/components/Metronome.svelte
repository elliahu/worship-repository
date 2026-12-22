<script lang="ts">
    import Play from "@lucide/svelte/icons/play";
    import Square from "@lucide/svelte/icons/square";
    import * as Popover from "$lib/components/ui/popover/index.js";
    import { buttonVariants } from "$lib/components/ui/button/index.js";
    import { Input } from "$lib/components/ui/input/index.js";
    import { Label } from "$lib/components/ui/label/index.js";
    import { Switch } from "$lib/components/ui/switch/index.js";
    import * as Select from "$lib/components/ui/select/index.js";
    import ToolbarButton from "./ToolbarButton.svelte";

    let { bpm: songBpm, meter: songMeter }: { bpm?: number; meter?: string } = $props();

    // preselected from the song, editable by the user, reset when the song/arrangement changes
    let bpm = $derived(songBpm || 120);
    let meter = $derived(songMeter?.trim() || "4/4");
    let accent = $state(true);
    let playing = $state(false);

    const meters = $derived([
        ...new Set(["2/4", "3/4", "4/4", "5/4", "6/8", "7/8", "12/8", meter]),
    ]);
    // shortcut: clicks every numerator beat at the given bpm (6/8 = 6 clicks), upgrade if compound meters need dotted-beat pulses
    const beatsPerBar = $derived(Math.max(1, parseInt(meter) || 4));
    const safeBpm = $derived(Math.min(300, Math.max(20, bpm || 120)));

    let ctx: AudioContext | undefined;

    function click(time: number, high: boolean) {
        const osc = ctx!.createOscillator();
        const gain = ctx!.createGain();
        osc.frequency.value = high ? 1600 : 1000;
        gain.gain.setValueAtTime(0.6, time);
        gain.gain.exponentialRampToValueAtTime(0.001, time + 0.05);
        osc.connect(gain).connect(ctx!.destination);
        osc.start(time);
        osc.stop(time + 0.05);
    }

    function toggle() {
        // create/resume audio inside the click so mobile browsers allow sound
        ctx ??= new AudioContext();
        ctx.resume();
        playing = !playing;
    }

    function onkeydown(e: KeyboardEvent) {
        if (e.key.toLowerCase() !== "m" || e.repeat || e.ctrlKey || e.metaKey || e.altKey) return;
        if ((e.target as HTMLElement).closest("input, textarea, select, [contenteditable]")) return;
        toggle();
    }

    // Look-ahead scheduler: timers are imprecise, so queue clicks on the audio clock ~100 ms ahead.
    $effect(() => {
        if (!playing || !ctx) return;
        const audio = ctx;
        const interval = 60 / safeBpm;
        const beats = beatsPerBar;
        const accentFirst = accent;
        let next = audio.currentTime + 0.05;
        let beat = 0;

        const id = setInterval(() => {
            while (next < audio.currentTime + 0.1) {
                click(next, accentFirst && beat === 0);
                next += interval;
                beat = (beat + 1) % beats;
            }
        }, 25);
        return () => clearInterval(id);
    });

    $effect(() => () => {
        ctx?.close();
    });
</script>

<svelte:window {onkeydown} />

<div class="flex items-center">
    <ToolbarButton
        label={`${playing ? "Stop" : "Start"} metronome (M)`}
        onclick={toggle}
    >
        {#if playing}<Square strokeWidth={1} />{:else}<Play strokeWidth={1} />{/if}
    </ToolbarButton>
    <Popover.Root>
        <Popover.Trigger
            class={buttonVariants({ variant: "ghost", size: "default", class: "h-10 md:h-8 tabular-nums" })}
            aria-label="Metronome settings"
            title="Metronome settings"
        >
            ♩ {safeBpm} · {meter}
        </Popover.Trigger>
        <Popover.Content align="start" class="w-60 gap-3">
            <div class="grid gap-1.5">
                <Label for="metronome-bpm">Tempo (bpm)</Label>
                <Input id="metronome-bpm" type="number" min="20" max="300" bind:value={bpm} />
            </div>
            <div class="grid gap-1.5">
                <Label>Meter</Label>
                <Select.Root type="single" bind:value={meter} name="meter">
                    <Select.Trigger class="w-full">{meter}</Select.Trigger>
                    <Select.Content>
                        {#each meters as m}
                            <Select.Item value={m} label={m}>{m}</Select.Item>
                        {/each}
                    </Select.Content>
                </Select.Root>
            </div>
            <div class="flex items-center justify-between">
                <Label for="metronome-accent">Highlight first beat</Label>
                <Switch id="metronome-accent" bind:checked={accent} />
            </div>
        </Popover.Content>
    </Popover.Root>
</div>
