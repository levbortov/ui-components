<script lang="ts">
 import { MenuTrigger as Primitive } from '@ui-sdk/svelte/menu';
 import type { ComponentProps } from 'svelte';
 import './menu.css';
 import '../button.css';
 let { class: className, ...rest }: ComponentProps<typeof Primitive> = $props();
</script>
<Primitive {...rest} class={['ui-button ui-menu-trigger', className]} />
