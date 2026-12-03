<script lang="ts">
 import type { SvelteHTMLElements } from 'svelte/elements';
 import './alert.css';
 let { class: className, children, ...rest }: SvelteHTMLElements['div'] = $props();
</script>
<div {...rest} class={['ui-alert-title', className]}>{@render children?.()}</div>
