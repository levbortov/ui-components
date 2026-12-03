<script lang="ts">
 import { Checkbox as Primitive, CheckboxIndicator, type CheckedState } from '@ui-sdk/svelte/checkbox';
 import type { ComponentProps } from 'svelte';
 import './checkbox.css';
 
 let { class: className, checked = $bindable(), ...rest }: Omit<ComponentProps<typeof Primitive>, 'children' | 'checked'> & { checked?: CheckedState } = $props();
</script>
<Primitive {...rest} class={['ui-checkbox', className]} bind:checked><CheckboxIndicator class="ui-checkbox-indicator" aria-hidden="true"><svg viewBox="0 0 16 16" width="16" height="16" fill="none" aria-hidden="true"><path class="ui-checkbox-check" d="M4 8l3 3 5-6" stroke="currentColor" stroke-width="2"/><path class="ui-checkbox-mixed" d="M4 8h8" stroke="currentColor" stroke-width="2"/></svg></CheckboxIndicator></Primitive>
