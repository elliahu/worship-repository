<script lang="ts">
    import Minus from "@lucide/svelte/icons/minus";
    import Plus from "@lucide/svelte/icons/plus";
    import * as Tooltip from "$lib/components/ui/tooltip/index.js";
    import ToolbarButton from "./ToolbarButton.svelte";

    let { value = $bindable(0) }: { value: number } = $props();
</script>

<div class="flex items-center">
    <ToolbarButton label="Transpose one semitone down" onclick={() => value--}>
        <Minus />
    </ToolbarButton>
    <Tooltip.Root>
        <Tooltip.Trigger class="w-6 text-center tabular-nums text-sm">{value}</Tooltip.Trigger>
        <Tooltip.Content><p>Current transposition in semitones</p></Tooltip.Content>
    </Tooltip.Root>
    <ToolbarButton label="Transpose one semitone up" onclick={() => value++}>
        <Plus />
    </ToolbarButton>
</div>
