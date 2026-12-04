<script lang="ts">
 import { PopoverTrigger as Primitive } from '@ui-sdk/svelte/popover';
 import type { ComponentProps } from 'svelte';
 import './popover.css';
 import '../button.css';
 let { class: className, ...rest }: ComponentProps<typeof Primitive> = $props();
</script>
<Primitive {...rest} class={['ui-button ui-popover-trigger', className]} />
