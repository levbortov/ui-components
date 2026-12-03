<script lang="ts">
 import type { SvelteHTMLElements } from 'svelte/elements';
 import './table.css';
 let { class: className, children, ...rest }: SvelteHTMLElements['caption'] = $props();
</script>
<caption {...rest} class={['ui-table-caption', className]}>{@render children?.()}</caption>
