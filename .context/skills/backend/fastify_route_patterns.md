<!--
  source: static
  generated: 2026-04-19T21:18:34+00:00
  description: Skills para el stack backend
  sync: manual
-->

# Fastify Route Patterns

## Estructura

```
src/routes/
├── auth.ts
├── payments.ts
└── health.ts
```

## Convenciones

- Un archivo de rutas por dominio.
- Registrar rutas como plugins Fastify.
- Esquemas de validacion con JSON Schema o TypeBox.
- Handlers delegan a servicios, no contienen logica de negocio.

## Patron base

```typescript
import { FastifyInstance } from 'fastify'
import { Type } from '@sinclair/typebox'

export default async function paymentRoutes(fastify: FastifyInstance) {
  const bodySchema = Type.Object({
    amount: Type.Number({ minimum: 0 }),
    currency: Type.String({ minLength: 3, maxLength: 3 }),
  })

  fastify.post('/payments', {
    schema: { body: bodySchema },
  }, async (request, reply) => {
    const result = await paymentService.process(request.body)
    return reply.code(201).send(result)
  })
}
```

## Reglas

- Nunca usar `any`. Tipar request body, params, query.
- Errores con `reply.code(n).send({ error, message })`.
- Hooks de auth via `fastify.addHook('onRequest', authHook)`.
