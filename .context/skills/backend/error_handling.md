<!--
  source: static
  generated: 2026-04-20T01:21:06+00:00
  description: Skills para el stack backend
  sync: manual
-->

# Manejo de Errores

## Jerarquia

```typescript
class AppError extends Error {
  constructor(
    message: string,
    public readonly code: string,
    public readonly statusCode: number,
    public readonly isOperational: boolean = true,
  ) {
    super(message)
  }
}

class ValidationError extends AppError {
  constructor(message: string) {
    super(message, 'VALIDATION_ERROR', 400)
  }
}

class NotFoundError extends AppError {
  constructor(resource: string) {
    super(`${resource} not found`, 'NOT_FOUND', 404)
  }
}

class PaymentError extends AppError {
  constructor(message: string) {
    super(message, 'PAYMENT_ERROR', 422)
  }
}
```

## Reglas

- Siempre lanzar subclases de `AppError`, nunca `Error` generico.
- `isOperational = false` para errores inesperados (bugs).
- Los errores operacionales se responden al cliente con detalle.
- Los no-operacionales responden 500 generico, se loguea el stack.
- Nunca exponer stack traces en production.
- Formato de respuesta de error: `{ error: string, code: string, message: string, details?: unknown }`.
