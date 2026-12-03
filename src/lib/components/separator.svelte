<script lang="ts">
 import type { HTMLAttributes } from 'svelte/elements';
 import './separator.css';
 let { orientation = 'horizontal', decorative = false, class: className, ...rest }: Omit<HTMLAttributes<HTMLElement>, 'children'> & { orientation?: 'horizontal' | 'vertical'; decorative?: boolean } = $props();
</script>
{#if orientation === 'horizontal' && !decorative}
 <hr {...rest} class={['ui-separator', className]} data-orientation={orientation} />
{:else}
 <div {...rest} class={['ui-separator', className]} data-orientation={orientation} data-decorative={decorative ? '' : undefined} role={decorative ? undefined : 'separator'} aria-orientation={decorative ? undefined : orientation} aria-hidden={decorative ? 'true' : undefined}></div>
{/if}
