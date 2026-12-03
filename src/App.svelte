<script lang="ts">
  import { Input } from '@ui-sdk/svelte/input';
</script>

<main class="ui-typography">
  <h1>UI Components</h1>
  <p>Технический фундамент. Проверка подключения Svelte, общих токенов и UI SDK.</p>
  <section aria-labelledby="sdk-test">
    <h2 id="sdk-test">Проверка импорта SDK</h2>
    <label for="sdk-input">Тестовое поле</label>
    <Input id="sdk-input" placeholder="Проверка ввода" />
    <p class="note">Временный диагностический пример; не реализация библиотечного Input.</p>
  </section>
</main>

<style>
  main {
    max-width: 40rem;
    margin: var(--ui-space-8) auto;
    padding: var(--ui-space-4);
    background: var(--ui-surface);
  }
  section {
    display: grid;
    gap: var(--ui-space-2);
    border-top: var(--ui-border-width) solid var(--ui-divider);
  }
  .note {
    color: var(--ui-text-muted);
    font-size: var(--ui-text-xs);
    line-height: var(--ui-leading-xs);
  }
</style>
