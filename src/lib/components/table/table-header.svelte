<script lang="ts">
 import type { SvelteHTMLElements } from 'svelte/elements';
 import './table.css';
 let { class: className, children, ...rest }: SvelteHTMLElements['thead'] = $props();
</script>
<thead {...rest} class={['ui-table-header', className]}>{@render children?.()}</thead>
