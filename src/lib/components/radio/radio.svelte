<script lang="ts">
 import { Radio as Primitive, RadioIndicator } from '@ui-sdk/svelte/radio';
 import type { ComponentProps } from 'svelte';
 import './radio.css';
 let { class: className, value, ...rest }: Omit<ComponentProps<typeof Primitive>, 'children' | 'value'> & { value: string } = $props();
</script>
<Primitive {...rest} {value} class={['ui-radio', className]}><RadioIndicator class="ui-radio-indicator" aria-hidden="true"/></Primitive>
