<!--
  source: static
  generated: 2026-04-20T02:19:43+00:00
  description: Skills para el stack frontend
  sync: manual
-->

# Estructura de Componentes

## Convenciones

- Un componente por archivo. Nombre PascalCase: `PaymentForm.vue`.
- Ubicacion: `src/components/{domain}/PaymentForm.vue`.
- Subcomponentes del dominio en el mismo directorio.
- Componentes compartidos en `src/components/shared/`.

## Estructura interna del SFC

```vue
<script setup lang="ts">
// 1. Imports
// 2. Props / Emits
// 3. Composables
// 4. State reactivo
// 5. Computed
// 6. Methods
// 7. Lifecycle hooks
</script>

<template>
  <!-- HTML semantic, clases Tailwind -->
</template>
```

## Reglas

- Componentes menores a 150 lineas de template. Si es mas grande, extraer subcomponentes.
- No logica de negocio en el template. Usar computed o methods.
- Slots para contenido variable, no props con HTML.
