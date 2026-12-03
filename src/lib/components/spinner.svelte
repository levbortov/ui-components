<script lang="ts">
 import type { SvelteHTMLElements } from 'svelte/elements';
 import './spinner.css';
 let { decorative = false, label = 'Loading…', class: className, ...rest }: Omit<SvelteHTMLElements['span'], 'children'> & { decorative?: boolean; label?: string } = $props();
</script>
<span {...rest} class={['ui-spinner', className]} role={decorative ? undefined : 'status'} aria-hidden={decorative ? 'true' : undefined}>
 <span class="ui-spinner-ring" aria-hidden="true"></span>
 {#if !decorative}<span>{label}</span>{/if}
</span>
