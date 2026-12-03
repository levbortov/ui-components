<script lang="ts" generics="T extends string = string">
 import { RadioGroup as Primitive } from '@ui-sdk/svelte/radio';
 import type { ComponentProps } from 'svelte';
 import './radio.css';
 let { class: className, value = $bindable(), ...rest }: ComponentProps<typeof Primitive<T>> = $props();
</script>
<Primitive {...rest} class={['ui-radio-group', className]} bind:value />
