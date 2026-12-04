<script lang="ts" generics="Payload = unknown">
 import { TooltipContent as Primitive } from '@ui-sdk/svelte/tooltip';
 import type { ComponentProps } from 'svelte';
 import './tooltip.css';
 
 let { class: className, ...rest }: ComponentProps<typeof Primitive<Payload>> = $props();
</script>
<Primitive {...rest} class={['ui-tooltip-content', className]} />
