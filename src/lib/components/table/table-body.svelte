<script lang="ts">
 import type { SvelteHTMLElements } from 'svelte/elements';
 import './table.css';
 let { class: className, children, ...rest }: SvelteHTMLElements['tbody'] = $props();
</script>
<tbody {...rest} class={['ui-table-body', className]}>{@render children?.()}</tbody>
