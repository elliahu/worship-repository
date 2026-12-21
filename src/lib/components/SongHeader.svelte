<script lang="ts">
    let { title, author }: { title: string; author?: string } = $props();
</script>

<div class="mb-4">
    <h1 class="text-2xl md:text-3xl font-bold tracking-tight">{title}</h1>
    {#if author}
        <p class="text-muted-foreground">by {author}</p>
    {/if}
</div>
