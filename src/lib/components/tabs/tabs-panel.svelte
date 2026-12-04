<script lang="ts">
 import { TabsPanel as Primitive } from '@ui-sdk/svelte/tabs';
 import type { ComponentProps } from 'svelte';
 import './tabs.css';
 
 let { class: className, value, ...rest }: ComponentProps<typeof Primitive> = $props();
</script>
<Primitive {...rest} {value} class={['ui-tabs-panel', className]} />
