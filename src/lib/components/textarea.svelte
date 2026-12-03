<script lang="ts">
 import { Textarea as Primitive } from '@ui-sdk/svelte/textarea';
 import type { ComponentProps } from 'svelte';
 import './textarea.css';
 let { class: className, value = $bindable(), ...rest }: ComponentProps<typeof Primitive> = $props();
</script>
<Primitive {...rest} class={['ui-textarea', className]} bind:value />
