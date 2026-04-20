<!--
  source: static
  generated: 2026-04-20T02:19:43+00:00
  description: Skills para el stack backend
  sync: manual
-->

# Arquitectura Hexagonal

## Capas

```
src/
├── domain/           # Entidades, value objects, reglas de negocio puras
│   ├── entities/
│   ├── value_objects/
│   └── ports/        # Interfaces (contratos) que el dominio define
├── application/      # Casos de uso (orchestran domain + infra)
│   └── use_cases/
├── infrastructure/   # Implementaciones de ports (DB, APIs externas)
│   ├── repositories/
│   └── clients/
└── presentation/     # Fastify routes, controllers
    └── routes/
```

## Reglas

- **Domain** no importa nada de fuera. Cero dependencias externas.
- **Application** importa solo domain y ports.
- **Infrastructure** implementa los ports definidos en domain.
- **Presentation** llama a application, nunca a infrastructure directamente.

## Flujo

```
Route -> UseCase -> Domain (logica pura)
              |
              v
          Port (interface)
              |
              v
          Repository (implementacion en infrastructure)
```
