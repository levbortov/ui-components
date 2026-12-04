<script lang="ts">
 import { MenuItem as Primitive } from '@ui-sdk/svelte/menu';
 import type { ComponentProps } from 'svelte';
 import './menu.css';
 
 let { class: className, ...rest }: ComponentProps<typeof Primitive> = $props();
</script>
<Primitive {...rest} class={['ui-menu-item', className]} />
