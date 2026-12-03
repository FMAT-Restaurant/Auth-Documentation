# Arquitectura del Sistema, Componentes y Flujos Técnicos

## Diagrama de Contenedores y Flujo Perimetral

La solución articula dos elementos técnicos bajo la responsabilidad directa del equipo de **Auth**: el servicio de **Autenticación y Autorización (Auth MS)** y el **API Gateway**.

> **Auth no publica eventos de dominio.** El servicio no depende de un broker de mensajería (RabbitMQ) ni emite eventos asíncronos. Los servicios que necesiten datos del personal los consultan por HTTP en `GET /api/v1/staff` (PBAC), y la identidad del usuario llega en cada petición a través del JWT y las cabeceras `X-User-*` que inyecta el Gateway.

```mermaid
flowchart TD
    subgraph Clientes["Clientes Web / Terminales"]
        AdminApp["Web Admin Panel<br/>(Dashboard de Gerente)"]
        StaffApp["POS / Terminal Táctil / KDS<br/>(Personal Operativo)"]
    end

    subgraph PerimetroSeguridad["Perímetro de Red Pública / DMZ"]
        Gateway["API GATEWAY<br/>- Reverse Proxy & Enrutador<br/>- Validador Criptográfico JWT<br/>- Inspector de Restricción TEMPORARY<br/>- Autorizador PBAC / Inyector X-User-*"]
    end

    subgraph RedInterna["Red Privada de Microservicios"]
        AuthMS["MICROSERVICIO AUTH<br/>- Core de Autenticación<br/>- Emisor de JWT / Refresh Tokens<br/>- Gestor de Permisos PBAC y Etiquetas de Rol<br/>- Generador de Staff ID (E000001)"]
        MenuMS["Servicio Menu"]
        OrdersMS["Servicio Orders + KDS"]
        SalaMS["Servicio Sala / Host"]
        InventoryMS["Servicio Inventory"]
        BillingMS["Servicio Billing"]
    end

    subgraph Infraestructura["Persistencia"]
        AuthDB[("Base de Datos Auth<br/>(PostgreSQL)")]
    end

    AdminApp -->|"HTTPS (JSON REST)"| Gateway
    StaffApp -->|"HTTPS (JSON REST)"| Gateway

    Gateway -->|"/api/v1/auth/*"| AuthMS
    Gateway -->|"/api/v1/menu/* con X-User-Permissions"| MenuMS
    Gateway -->|"/api/v1/orders/* con X-User-Permissions"| OrdersMS
    Gateway -->|"/api/v1/sala/* con X-User-Permissions"| SalaMS
    Gateway -->|"/api/v1/inventory/* con X-User-Permissions"| InventoryMS
    Gateway -->|"/api/v1/billing/* con X-User-Permissions"| BillingMS

    AuthMS <--> AuthDB
```

---

## El Rol del API Gateway en la Autorización Perimetral

El **API Gateway** actúa como el guardián perimetral del sistema. Ningún microservicio interno (Menu, Orders, Sala, Inventory, Billing) expone sus puertos directamente al internet público.

### Responsabilidades Perimetrales del Gateway:
1. **Validación Criptográfica de JWT:** Verifica la firma digital del token (`RS256` o `HS256`), la expiración temporal (`exp`) y el emisor (`iss`).
2. **Evaluación de Contraseña Temporal (`passwordStatus == TEMPORARY`):**
   - Si un usuario presenta un token con `mustChangePassword: true`, el API Gateway **rechaza** cualquier petición dirigida a microservicios operativos (`/api/v1/orders/*`, `/api/v1/inventory/*`, etc.) con un código HTTP `403 Forbidden` y el error estructurado `PASSWORD_CHANGE_REQUIRED`.
   - Únicamente permite peticiones dirigidas a:
     - `POST /api/v1/auth/change-initial-password`
     - `POST /api/v1/auth/logout`
     - `GET /api/v1/auth/me`
3. **Control de Acceso Basado en Permisos (PBAC):**
   - El Gateway puede validar a nivel perimetral que el token cuente con el permiso requerido para la ruta (o delegar la verificación fina al microservicio downstream mediante cabeceras).
4. **Propagación Segura de Identidad y Permisos (Header Sanitization):**
   El API Gateway elimina cualquier cabecera `X-User-*` proveniente del cliente exterior para prevenir inyección de identidad (*Header Spoofing*), y tras validar el JWT, inyecta cabeceras confiables hacia la red interna:
   - `X-User-Id`: UUID único del usuario.
   - `X-Staff-Id`: Identificador `XYYYYYY` (ej. `M000104`, o `ADMIN` para gerentes).
   - `X-User-Roles`: Lista separada por comas (`HOST,MESERO,ROL_SUBADMIN`).
   - `X-User-Permissions`: Lista de permisos granulares separada por comas (`inventory:view,inventory:ingredients:create`).

---

## Especificación del Token de Acceso (JWT)

El token de acceso emitido por el servicio Auth es un JSON Web Token estándar (RFC 7519) firmado con algoritmo simétrico `HS256`.

### Formato de Cabecera (Header)
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

### Formato de Carga Útil (Payload / Claims)
```json
{
  "iss": "urn:fmat:restaurant:auth",
  "sub": "usr_9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "aud": "urn:fmat:restaurant",
  "iat": 1790294400,
  "exp": 1790298000,
  "staffId": "M000104",
  "email": null,
  "roles": [
    "MESERO"
  ],
  "permissions": [
    "orders:view",
    "orders:create",
    "menu:view",
    "sala:tables:view"
  ],
  "mustChangePassword": false
}
```

### Definición de Claims:
- `iss`: Emisor, siempre `urn:fmat:restaurant:auth`. Lo verifican el API Gateway (`auth-perimeter`) y Sala.
- `aud`: Audiencia, `urn:fmat:restaurant` (constante `JWT_AUDIENCE` en Auth-Backend). La verifican Auth-Backend y el API Gateway (`auth-perimeter`, variable `JWT_AUDIENCE`); un token sin `aud` o con otro valor recibe `401`. Si se cambia, debe cambiarse en ambos a la vez. *(La versión inicial de esta ERS proponía `urn:fmat:restaurant:api`; se adoptó `urn:fmat:restaurant` al implementarlo en Auth-Backend #39.)*
- `sub`: Identificador universal único del usuario (UUID v4).
- `staffId`: Identificador estructurado `XYYYYYY`. Para el Administrador/Gerente toma el valor literal `ADM000001` o `ADMIN`.
- `roles`: Arreglo de cadenas con los códigos de roles asignados (`ADMINISTRADOR`, `HOST`, `ALMACENISTA`, `MESERO`, `CHEF_MASTER` o roles personalizados `ROL_*`).
- `permissions`: Arreglo de strings con los códigos canónicos de permisos asignados al usuario (`<modulo>:<recurso>:<accion>`). Para el Gerente/Administrador contiene `["*"]`.
- `mustChangePassword`: Booleano que indica si el usuario debe actualizar obligatoriamente su clave temporal antes de operar.

---

## Modelo Entidad-Relación y Persistencia

El modelo de datos relacional de Auth soporta roles del sistema y roles personalizados con permisos granulares por microservicio:

```mermaid
erDiagram
    USER ||--o| STAFF_PROFILE : "extiende (si es personal)"
    USER ||--o{ USER_ROLE : "tiene asignados"
    ROLE ||--o{ USER_ROLE : "es asignado a"
    USER ||--o{ REFRESH_TOKEN : "mantiene sesiones"
    USER ||--o{ AUDIT_LOG : "registra eventos"

    USER {
        uuid id PK
        string user_type "ADMIN, STAFF"
        string email UK "Solo para administrador inicial"
        string password_hash
        string password_status "TEMPORARY, ACTIVE"
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    STAFF_PROFILE {
        uuid user_id PK, FK
        string staff_id UK "XYYYYYY único en la base de datos"
        string first_name
        string last_name
        string phone
        timestamp hired_at
    }

    SYSTEM_PERMISSION {
        string code PK "inventory:ingredients:create, etc."
        string module "inventory, menu, orders, kitchen, sala, billing"
        string name
        string description
    }

    STAFF_PERMISSION {
        uuid user_id PK, FK
        string permission_code PK, FK
        timestamp assigned_at
        uuid assigned_by_user_id FK
    }

    REFRESH_TOKEN {
        uuid id PK
        uuid user_id FK
        string token_hash UK
        timestamp expires_at
        boolean is_revoked
        timestamp created_at
    }

    AUDIT_LOG {
        uuid id PK
        uuid user_id FK
        string action "LOGIN_SUCCESS, PWD_CHANGED, PERMISSIONS_UPDATED"
        string ip_address
        string user_agent
        timestamp created_at
    }
```

---

## Flujo de Primer Ingreso y Forzado de Contraseña

Este diagrama de secuencia ilustra el flujo de control cuando un miembro del personal ingresa con su clave temporal:

```mermaid
sequenceDiagram
    actor Staff as Miembro del Personal
    participant UI as Frontend / Dashboard
    participant GW as API Gateway
    participant Auth as Servicio Auth
    participant Ops as Microservicio Operativo (ej. Inventory)

    Staff->>UI: Ingresa Staff ID (E000104) y Contraseña Temporal
    UI->>GW: POST /api/v1/auth/login { identifier, password }
    GW->>Auth: Valida credenciales
    Auth-->>GW: Token JWT (mustChangePassword: true) + Refresh Token
    GW-->>UI: 200 OK + Payload con { mustChangePassword: true }

    UI->>UI: Detecta mustChangePassword == true<br/>Redirige obligatoriamente a modal/vista /change-password

    opt Intento de evasión hacia microservicio operativo
        Staff->>UI: Intenta navegar a /inventory
        UI->>GW: GET /api/v1/inventory/ingredients (Bearer JWT)
        GW->>GW: Detecta mustChangePassword: true
        GW-->>UI: 403 Forbidden { code: "PASSWORD_CHANGE_REQUIRED" }
        UI->>Staff: Muestra alerta: "Debe cambiar su contraseña para continuar"
    end

    Staff->>UI: Introduce Nueva Contraseña Personal
    UI->>GW: POST /api/v1/auth/change-initial-password { currentPassword, newPassword }
    GW->>Auth: Actualiza hash y establece password_status = 'ACTIVE'
    Auth-->>GW: Nuevo Token JWT (mustChangePassword: false)
    GW-->>UI: 200 OK + Nuevo JWT
    UI->>UI: Habilita navegación normal al Dashboard según sus permisos concedidos
```

---

## Sin Eventos de Dominio (Decisión de Arquitectura)

El servicio Auth **no publica eventos** ni depende de un broker de mensajería. Versiones anteriores de este documento describían un exchange `restaurant.staff.events` en RabbitMQ con eventos `staff.created`, `staff.roles.updated`, `staff.status.changed` y `staff.deleted`; esa integración se **retiró** porque ningún microservicio la consumía y añadía una dependencia de infraestructura sin uso.

- **Consulta de personal:** los servicios que necesiten la lista de empleados (por ejemplo, Sala para saber quién puede atender mesas) la obtienen con `GET /api/v1/staff`, autorizados por PBAC (`staff:view`).
- **Identidad en cada petición:** el `staffId`, los roles y los permisos del usuario llegan a cada microservicio en las cabeceras `X-User-*` que inyecta el API Gateway tras validar el JWT.
- **Salud del servicio:** `GET /health` solo reporta el estado del propio servicio (`status`, `timestamp`, `uptime`); no incluye dependencias de broker.
