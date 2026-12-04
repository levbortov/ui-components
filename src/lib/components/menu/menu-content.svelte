<script lang="ts" generics="Payload = unknown">
 import { MenuContent as Primitive } from '@ui-sdk/svelte/menu';
 import type { ComponentProps } from 'svelte';
 import './menu.css';
 
 let { class: className, ...rest }: ComponentProps<typeof Primitive<Payload>> = $props();
</script>
<Primitive {...rest} class={['ui-menu-content', className]} />
