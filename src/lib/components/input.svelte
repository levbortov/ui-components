<script lang="ts">
 import { Input as Primitive } from '@ui-sdk/svelte/input';
 import type { ComponentProps } from 'svelte';
 import './input.css';
 
 let { class: className, value = $bindable(), ...rest }: ComponentProps<typeof Primitive> = $props();
</script>
<Primitive {...rest} class={['ui-input', className]} bind:value />
