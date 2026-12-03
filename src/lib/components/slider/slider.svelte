<script lang="ts">
 import { Slider as Primitive } from '@ui-sdk/svelte/slider';
 import type { ComponentProps } from 'svelte';
 import './slider.css';
 let { class: className, value = $bindable(), ...rest }: ComponentProps<typeof Primitive> & { value?: number | number[] } = $props();
</script>
<Primitive {...rest} class={['ui-slider', className]} bind:value />
