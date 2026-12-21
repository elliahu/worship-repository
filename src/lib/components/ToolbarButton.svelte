<script lang="ts">
    import type { Snippet } from "svelte";
    import { mergeProps } from "bits-ui";
    import * as Tooltip from "$lib/components/ui/tooltip/index.js";
    import { Button } from "$lib/components/ui/button/index.js";

    let {
        label,
        onclick,
        children,
    }: { label: string; onclick: () => void; children: Snippet } = $props();
</script>

<Tooltip.Root>
    <Tooltip.Trigger>
        {#snippet child({ props })}
            <Button {...mergeProps(props, { onclick })} variant="ghost" size="icon" aria-label={label}>
                {@render children()}
            </Button>
        {/snippet}
    </Tooltip.Trigger>
    <Tooltip.Content><p>{label}</p></Tooltip.Content>
</Tooltip.Root>
