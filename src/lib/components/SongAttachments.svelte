<script lang="ts">
    import Paperclip from "@lucide/svelte/icons/paperclip";
    import ExternalLink from "@lucide/svelte/icons/external-link";
    import * as Popover from "$lib/components/ui/popover/index.js";
    import { buttonVariants } from "$lib/components/ui/button/index.js";
    import type { Attachment } from "$lib/types";

    let { attachments }: { attachments: Attachment[] } = $props();
</script>

<Popover.Root>
    <Popover.Trigger
        class={buttonVariants({ variant: "ghost", size: "default", class: "h-10 md:h-8" })}
        aria-label="Attachments"
        title="Attachments"
    >
        <Paperclip />{attachments.length}
    </Popover.Trigger>
    <Popover.Content align="start" class="w-80">
        {#each attachments as att}
            <a
                href={att.link}
                target="_blank"
                rel="noopener noreferrer"
                class="flex items-center gap-2 rounded-md p-2 hover:bg-muted"
            >
                <div class="min-w-0 flex-1">
                    <div class="truncate font-medium">{att.display_name ?? att.filename}</div>
                    <div class="truncate text-xs text-muted-foreground">{att.filename}</div>
                </div>
                <ExternalLink class="size-4 shrink-0" />
            </a>
        {/each}
    </Popover.Content>
</Popover.Root>
