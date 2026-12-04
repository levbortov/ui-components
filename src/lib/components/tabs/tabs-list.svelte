<script lang="ts">
 import { TabsList as Primitive } from '@ui-sdk/svelte/tabs';
 import type { ComponentProps } from 'svelte';
 import './tabs.css';
 
 let { class: className, ...rest }: ComponentProps<typeof Primitive> = $props();
</script>
<Primitive {...rest} class={['ui-tabs-list', className]} />
