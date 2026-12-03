<script lang="ts">
 import type { SvelteHTMLElements } from 'svelte/elements';
 import './table.css';
 let { class: className, children, ...rest }: SvelteHTMLElements['tr'] = $props();
</script>
<tr {...rest} class={['ui-table-row', className]}>{@render children?.()}</tr>
