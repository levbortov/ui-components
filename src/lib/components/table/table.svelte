<script lang="ts">
 import type { SvelteHTMLElements } from 'svelte/elements';
 import './table.css';
 let { class: className, children, ...rest }: SvelteHTMLElements['table'] = $props();
</script>
<table {...rest} class={['ui-table', className]}>{@render children?.()}</table>
