<script lang="ts" generics="Payload = unknown">
 import { PopoverContent as Primitive } from '@ui-sdk/svelte/popover';
 import type { ComponentProps } from 'svelte';
 import './popover.css';
 
 let { class: className, ...rest }: ComponentProps<typeof Primitive<Payload>> = $props();
</script>
<Primitive {...rest} class={['ui-popover-content', className]} />
