<!--
  source: static
  generated: 2026-04-16T07:32:12+00:00
  description: Skills transversales
  sync: manual
-->

# Convenciones TypeScript

## Estilo

- `strict: true` siempre. No `any`, no `@ts-ignore`.
- Tipos explicitos en firmas publicas (funciones exportadas, props).
- Interfaces para objetos, types para unions/intersections.
- Enums solo para conjuntos estables. Prefirir union types: `type Status = 'active' | 'inactive'`.

## Nombres

| Elemento | Convencion | Ejemplo |
|----------|-----------|---------|
| Archivos | kebab-case | `payment-service.ts` |
| Interfaces | PascalCase + sin prefijo I | `PaymentService` |
| Types | PascalCase | `PaymentStatus` |
| Funciones | camelCase | `processPayment()` |
| Constantes | UPPER_SNAKE | `MAX_RETRIES` |
| Generics | T, K, V o nombre descriptivo | `TEntity`, `TResponse` |

## Imports

- Orden: stdlib -> externos -> internos -> tipos.
- Usar `type` imports para solo-tipos: `import type { Payment } from './types'`.
- No barrel files (`index.ts` que re-exporta todo).
