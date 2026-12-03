<script lang="ts">
 import { SelectValue as Primitive } from '@ui-sdk/svelte/select';
 import type { ComponentProps } from 'svelte';
 import './select.css';
 
 let { class: className, ...rest }: ComponentProps<typeof Primitive> = $props();
</script>
<Primitive {...rest} class={['ui-select-value', className]} />
