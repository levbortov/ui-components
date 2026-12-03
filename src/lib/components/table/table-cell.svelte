<script lang="ts">
 import type { SvelteHTMLElements } from 'svelte/elements';
 import './table.css';
 let { class: className, children, numeric = false, ...rest }: SvelteHTMLElements['td'] & { numeric?: boolean } = $props();
</script>
<td {...rest} class={['ui-table-cell', className]} data-numeric={numeric ? "" : undefined}>{@render children?.()}</td>
