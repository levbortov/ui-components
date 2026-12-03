<script lang="ts">
 import type { SvelteHTMLElements } from 'svelte/elements';
 import './alert.css';
 let { variant = 'neutral', class: className, children, ...rest }: SvelteHTMLElements['div'] & { variant?: 'neutral' | 'success' | 'warning' | 'danger' } = $props();
</script>
<div {...rest} class={['ui-alert', className]} data-variant={variant}>{@render children?.()}</div>
