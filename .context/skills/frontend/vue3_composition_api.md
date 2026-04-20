<!--
  source: static
  generated: 2026-04-20T01:21:06+00:00
  description: Skills para el stack frontend
  sync: manual
-->

# Vue 3 Composition API

## Convenciones del equipo

- Usar `<script setup lang="ts">` como unico formato de SFC.
- Composables en `src/composables/` con prefijo `use` (`useAuth.ts`, `usePayments.ts`).
- Props y emits tipados con `defineProps<T>()` y `defineEmits<T>()`.

## Patrones

### Composable basico

```typescript
export function useFeature() {
  const state = ref<State>(initialState)

  function action() {
    // ...
  }

  return { state, action }
}
```

### Reactividad

- Preferir `computed` sobre `watch` cuando sea posible.
- Usar `watchEffect` para side-effects que dependen de multiples refs.
- Nunca mutar props directamente.
