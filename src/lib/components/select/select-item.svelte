<script lang="ts">
 import { SelectItem as Primitive, SelectItemIndicator } from '@ui-sdk/svelte/select';
 import type { ComponentProps } from 'svelte';
 import './select.css';
 
 let { class: className, children: content, ...rest }: ComponentProps<typeof Primitive> = $props();
</script>
<Primitive {...rest} class={['ui-select-item', className]}>{#snippet children(state)}<span class="ui-select-item-label">{@render content?.(state)}</span><SelectItemIndicator class="ui-select-indicator" aria-hidden="true">✓</SelectItemIndicator>{/snippet}</Primitive>
