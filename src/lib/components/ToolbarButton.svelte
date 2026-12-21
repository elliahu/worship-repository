<script lang="ts">
    import type { Snippet } from "svelte";
    import { mergeProps } from "bits-ui";
    import * as Tooltip from "$lib/components/ui/tooltip/index.js";
    import { Button } from "$lib/components/ui/button/index.js";

    let {
        label,
        onclick,
        children,
        class: className = "",
    }: { label: string; onclick: () => void; children: Snippet; class?: string } =
        $props();
</script>

<Tooltip.Root>
    <Tooltip.Trigger>
        {#snippet child({ props })}
            <Button {...mergeProps(props, { onclick })} variant="ghost" size="icon" class="size-10 md:size-8 {className}" aria-label={label}>
                {@render children()}
            </Button>
        {/snippet}
    </Tooltip.Trigger>
    <Tooltip.Content><p>{label}</p></Tooltip.Content>
</Tooltip.Root>
