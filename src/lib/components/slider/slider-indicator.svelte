<script lang="ts">
 import { SliderIndicator as Primitive } from '@ui-sdk/svelte/slider';
 import type { ComponentProps } from 'svelte';
 import './slider.css';
 let { class: className, ...rest }: ComponentProps<typeof Primitive> = $props();
</script>
<Primitive {...rest} class={['ui-slider-indicator', className]} />
