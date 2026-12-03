<script lang="ts">
 import { DialogBackdrop as Primitive } from '@ui-sdk/svelte/dialog';
 import type { ComponentProps } from 'svelte';
 import './dialog.css';
 
 let { class: className, ...rest }: ComponentProps<typeof Primitive> = $props();
</script>
<Primitive {...rest} class={['ui-dialog-backdrop', className]} />
