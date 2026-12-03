<script lang="ts">
 import type { SvelteHTMLElements } from 'svelte/elements';
 import './badge.css';
 let { variant = 'neutral', class: className, children, ...rest }: SvelteHTMLElements['span'] & { variant?: 'neutral' | 'success' | 'warning' | 'danger' } = $props();
</script>
<span {...rest} class={['ui-badge', className]} data-variant={variant}>{@render children?.()}</span>
