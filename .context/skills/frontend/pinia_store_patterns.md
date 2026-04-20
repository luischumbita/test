<!--
  source: static
  generated: 2026-04-20T02:19:43+00:00
  description: Skills para el stack frontend
  sync: manual
-->

# Pinia Store Patterns

## Estructura

```
src/stores/
├── auth.ts
├── payments.ts
└── ui.ts
```

## Convenciones

- Un store por dominio, no por componente.
- Usar Setup Stores (funcion) sobre Option Stores (objeto).
- Actions async manejan errores con try/catch y setean estado de error.
- No acceder al store fuera de `setup()` o composables.

## Patron base

```typescript
export const useFeatureStore = defineStore('feature', () => {
  const items = ref<Item[]>([])
  const loading = ref(false)
  const error = ref<string | null>(null)

  async function fetchAll() {
    loading.value = true
    error.value = null
    try {
      items.value = await api.getFeatures()
    } catch (e) {
      error.value = (e as Error).message
    } finally {
      loading.value = false
    }
  }

  return { items, loading, error, fetchAll }
})
```
