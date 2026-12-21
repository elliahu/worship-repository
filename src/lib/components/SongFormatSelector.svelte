<script lang="ts">
    import * as Select from "$lib/components/ui/select/index.js";

    let {
        options,
        value = $bindable(),
    }: { options: { label: string; value: string }[]; value: string } = $props();

    const triggerLabel = $derived(
        options.find((o) => o.value === value)?.label ?? "Select format",
    );
</script>

<Select.Root type="single" bind:value name="selectedFormat">
    <Select.Trigger>{triggerLabel}</Select.Trigger>
    <Select.Content>
        <Select.Group>
            <Select.Label>Format</Select.Label>
            {#each options as o}
                <Select.Item value={o.value} label={o.label}>{o.label}</Select.Item>
            {/each}
        </Select.Group>
    </Select.Content>
</Select.Root>
