<script lang="ts">
 import { TooltipTrigger as Primitive } from '@ui-sdk/svelte/tooltip';
 import type { ComponentProps } from 'svelte';
 import './tooltip.css';
 import '../button.css';
 let { class: className, ...rest }: ComponentProps<typeof Primitive> = $props();
</script>
<Primitive {...rest} class={['ui-button ui-tooltip-trigger', className]} />
