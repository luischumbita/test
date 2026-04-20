<!--
  source: static
  generated: 2026-04-20T01:40:37+00:00
  description: Skills transversales
  sync: manual
-->

# Estrategia de Testing

## Piramide

```
        /\
       /  \        E2E (pocas, criticas)
      /────\
     /  Intg \     Integration (por dominio)
    /──────────\
   /    Unit     \  Unit (muchas, rapido)
  /________________\
```

## Convenciones

- Framework: Vitest.
- Archivos: `*.spec.ts` junto al archivo que testea.
- Coverage minimo: 80% en `domain/` y `application/`.

## Unit tests

```typescript
describe('Payment.process', () => {
  it('should create a pending payment for valid input', () => {
    const payment = Payment.create({ amount: 100, currency: 'USD' })
    expect(payment.status).toBe('pending')
  })

  it('should reject negative amounts', () => {
    expect(() => Payment.create({ amount: -1, currency: 'USD' }))
      .toThrow(ValidationError)
  })
})
```

## Integration tests

- Usar la base de datos de test (PostgreSQL en Docker).
- Cada test en transaccion que se revierte al final.
- No mocks de la DB. Si hace falta, mock de APIs externas.

## Reglas

- No testear implementacion, testear comportamiento.
- Un assert conceptual por test.
- `describe` anidados maximo 2 niveles.
