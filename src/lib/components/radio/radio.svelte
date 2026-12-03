<script lang="ts">
 import { Radio as Primitive, RadioIndicator } from '@ui-sdk/svelte/radio';
 import type { ComponentProps } from 'svelte';
 import './radio.css';
 let { class: className, ...rest }: Omit<ComponentProps<typeof Primitive>, 'children'> = $props();
</script>
<Primitive {...rest} class={['ui-radio', className]}><RadioIndicator class="ui-radio-indicator" aria-hidden="true"/></Primitive>
