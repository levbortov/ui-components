<script lang="ts">
 import { SliderTrack as Primitive } from '@ui-sdk/svelte/slider';
 import type { ComponentProps } from 'svelte';
 import './slider.css';
 let { class: className, ...rest }: ComponentProps<typeof Primitive> = $props();
</script>
<Primitive {...rest} class={['ui-slider-track', className]} />
