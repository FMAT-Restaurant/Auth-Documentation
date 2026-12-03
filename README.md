<div align="center">

# Auth Documentation · FMAT Restaurant

![Tipo](https://img.shields.io/badge/tipo-especificaci%C3%B3n%20y%20dise%C3%B1o-111111)
![Materia](https://img.shields.io/badge/materia-Verificaci%C3%B3n%20y%20Validaci%C3%B3n-blue)
![Idioma](https://img.shields.io/badge/idioma-espa%C3%B1ol-444444)
![Estado](https://img.shields.io/badge/estado-especificaci%C3%B3n%20ERS%20aprobada-brightgreen)

</div>

## Propósito del Repositorio

Este repositorio contiene la definición documental, formal y verificable del bounded context **Auth** (Autenticación, Autorización y Gestión de Personal) del ecosistema distribuido **FMAT Restaurant**, desarrollado como proyecto integrador para la materia de *Verificación y Validación* en la Facultad de Matemáticas (UADY).

Adicionalmente, este repositorio centraliza las especificaciones operativas de las responsabilidades transversales asignadas al equipo de Auth:
1. **Microservicio de Autenticación y Autorización (Auth)**: Gestión autoritativa de restaurantes (tenants), credenciales, ciclo de vida del personal, roles como etiquetas dinámicas, matriz de permisos granulares (PBAC) y emisión de tokens criptográficos (JWT).
2. **API Gateway**: Perímetro de seguridad, validación de firmas digitales de acceso, autorización perimetral y propagación segura de contexto de usuario y permisos hacia microservicios internos.

> **Sin eventos de dominio:** Auth no publica eventos ni depende de un broker de mensajería (RabbitMQ). Los servicios que necesiten datos del personal los consultan en `GET /api/v1/staff`. Ver OPEN-AUTH-007 en [open.md](output/ers/open.md).

---

## Estructura Documental (ERS Modular)

Siguiendo la metodología de especificación formal y trazabilidad de requisitos del proyecto, la documentación se organiza modularmente en `output/ers/`:

```text
Auth-Documentation/
├── output/
│   └── ers/
│       ├── context.md                    # Contexto, límites de bounded context, actores y lenguaje ubicuo
│       ├── architecture.md               # Arquitectura del servicio, API Gateway y modelo de datos
│       ├── business-rules.md             # Reglas de negocio (BR-AUTH) e invariantes formales (INV-AUTH)
│       ├── functional-requirements.md    # Requisitos funcionales formales (REQ-AUTH) con métodos de verificación
│       ├── non-functional-requirements.md# Requisitos no funcionales (NFR-AUTH): seguridad, rendimiento y auditoría
│       ├── configuration.md              # Variables de entorno y perfiles
│       ├── traceability.md               # Matriz de trazabilidad (Requisitos, Reglas, Endpoints, Pruebas)
│       └── open.md                       # Decisiones consolidadas, supuestos y extensiones futuras
├── PROMPT_INTEGRACION_EQUIPOS.md         # Prompt maestro de integración para los equipos (Module Federation + Kong + PBAC)
└── README.md                             # Guía general de la especificación
```

---

## Índice Rápido de la Especificación

| Documento | Enlace | Resumen de Contenido |
| :--- | :--- | :--- |
| **00. Prompt de Integración para Equipos** | [PROMPT_INTEGRACION_EQUIPOS.md](PROMPT_INTEGRACION_EQUIPOS.md) | Prompt listo para copiar y pegar en agentes de IA para integrar Microfrontends, API Gateway Kong y catálogo oficial de permisos PBAC. |
| **01. Contexto y Dominio** | [context.md](output/ers/context.md) | Bounded context, modelo de autorización PBAC, roles como etiquetas dinámicas organizacionales y catálogo de permisos. |
| **02. Arquitectura y Componentes** | [architecture.md](output/ers/architecture.md) | Flujo perimetral API Gateway, esquema JWT con claims de permisos y modelo entidad-relación. |
| **03. Reglas de Negocio e Invariantes** | [business-rules.md](output/ers/business-rules.md) | Reglas de asignación de permisos, invariantes formales de unicidad de ID `E000001`, obligatoriedad de permisos y control de contraseñas temporales. |
| **04. Requisitos Funcionales** | [functional-requirements.md](output/ers/functional-requirements.md) | Catálogo formal de requisitos (`REQ-AUTH-001` al `REQ-AUTH-025`; REQ-AUTH-017 retirado) con criterio y método de verificación formal de V&V. |
| **05. Requisitos No Funcionales** | [non-functional-requirements.md](output/ers/non-functional-requirements.md) | Políticas criptográficas (Argon2id/bcrypt, RS256/Ed25519), latencias perimetrales y seguridad en descanso y tránsito. |
| **06. Configuración y Despliegue** | [configuration.md](output/ers/configuration.md) | Configuración de entorno, llaves de firma y perfiles de ejecución. |
| **07. Trazabilidad** | [traceability.md](output/ers/traceability.md) | Mapeo bidireccional entre requisitos, reglas de negocio, endpoints REST y casos de prueba. |
| **08. Puntos Abiertos** | [open.md](output/ers/open.md) | Decisiones consolidadas (ID prefijo `E`), supuestos de evaluación en Gateway y extensiones post-MVP. |

---

## Repositorios Relacionados del Ecosistema

- **Backend de Auth**: [`Auth-Backend`](https://github.com/FMAT-Restaurant/Auth-Backend)
- **Frontend de Auth**: [`Auth-Frontend`](https://github.com/FMAT-Restaurant/Auth-Frontend)
- **Documentación Central / Contratos**: [`Documentation`](https://github.com/FMAT-Restaurant/Documentation)
- **Servicio de Menú**: [`Menu-Documentation`](https://github.com/FMAT-Restaurant/Menu-Documentation)
- **Servicio de Órdenes y Cocina**: [`OrdersKDS-Documentation`](https://github.com/FMAT-Restaurant/OrdersKDS-Documentation)
- **Servicio de Inventario**: [`Inventory-Documentation`](https://github.com/FMAT-Restaurant/Inventory-Documentation)
