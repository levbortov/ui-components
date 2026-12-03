<script lang="ts">
 import type { SvelteHTMLElements } from 'svelte/elements';
 import './table.css';
 let { class: className, children, numeric = false, ...rest }: SvelteHTMLElements['th'] & { numeric?: boolean } = $props();
</script>
<th {...rest} class={['ui-table-head', className]} data-numeric={numeric ? "" : undefined}>{@render children?.()}</th>
