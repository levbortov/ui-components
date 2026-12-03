<script lang="ts">
 import type { SvelteHTMLElements } from 'svelte/elements';
 import './progress.css';
 let { class: className, value, max = 100, children, ...rest }: SvelteHTMLElements['progress'] = $props();
</script>
<progress {...rest} {max} {value} class={['ui-progress', className]}>{@render children?.()}</progress>
