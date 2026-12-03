<script lang="ts">
 import { Field as Primitive } from '@ui-sdk/svelte/field';
 import type { ComponentProps } from 'svelte';
 import './field.css';
 
 let { class: className, ...rest }: ComponentProps<typeof Primitive> = $props();
</script>
<Primitive {...rest} class={['ui-field', className]} />
