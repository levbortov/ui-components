<script lang="ts">
 import { PopoverTitle as Primitive } from '@ui-sdk/svelte/popover';
 import type { ComponentProps } from 'svelte';
 import './popover.css';
 
 let { class: className, ...rest }: ComponentProps<typeof Primitive> = $props();
</script>
<Primitive {...rest} class={['ui-popover-title', className]} />
