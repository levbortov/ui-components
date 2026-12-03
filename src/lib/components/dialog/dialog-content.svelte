<script lang="ts">
 import { DialogContent as Primitive } from '@ui-sdk/svelte/dialog';
 import type { ComponentProps } from 'svelte';
 import './dialog.css';
 
 let { class: className, ...rest }: ComponentProps<typeof Primitive> = $props();
</script>
<Primitive {...rest} class={['ui-dialog-content', className]} />
