<script lang="ts">
 import { Switch as Primitive, SwitchThumb } from '@ui-sdk/svelte/switch';
 import type { ComponentProps } from 'svelte';
 import './switch.css';
 let { class: className, checked = $bindable(), ...rest }: Omit<ComponentProps<typeof Primitive>, 'children' | 'checked'> & { checked?: boolean } = $props();
</script>
<Primitive {...rest} class={['ui-switch', className]} bind:checked><SwitchThumb class="ui-switch-thumb" aria-hidden="true"/></Primitive>
