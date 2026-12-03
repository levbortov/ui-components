<script lang="ts">
 import { DialogClose as Primitive } from '@ui-sdk/svelte/dialog';
 import type { ComponentProps } from 'svelte';
 import './dialog.css';
 import '../button.css';
 let { class: className, ...rest }: ComponentProps<typeof Primitive> = $props();
</script>
<Primitive {...rest} class={['ui-button ui-dialog-close', className]} />
