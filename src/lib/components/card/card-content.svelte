<script lang="ts">
 import type { SvelteHTMLElements } from 'svelte/elements';
 import './card.css';
 let { class: className, children, ...rest }: SvelteHTMLElements['div'] = $props();
</script>
<div {...rest} class={['ui-card-content', className]}>{@render children?.()}</div>
