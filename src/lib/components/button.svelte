<script lang="ts">
 import type { HTMLButtonAttributes } from 'svelte/elements';
 import './button.css';
 let { variant = 'secondary', type = 'button', class: className, children, ...rest }: HTMLButtonAttributes & { variant?: 'primary' | 'secondary' } = $props();
</script>
<button {...rest} {type} class={['ui-button', className]} data-variant={variant}>{@render children?.()}</button>
