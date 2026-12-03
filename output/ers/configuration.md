# Configuración, Despliegue y Variables de Entorno

## Variables de Entorno del Servicio Auth

El servicio **Auth** se configura de manera desacoplada mediante variables de entorno, siguiendo la metodología *Twelve-Factor App*.

| Variable | Tipo | Obligatoria | Valor por Defecto | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `NODE_ENV` | String | No | `development` | Entorno de ejecución (`development`, `test`, `production`). En `production` CORS solo acepta los orígenes de `CORS_ORIGINS`. |
| `PORT` | Integer | No | `4000` | Puerto TCP de escucha para la API de Auth. |
| `DATABASE_URL` | String | Sí¹ | — | Cadena de conexión PostgreSQL (`postgres://user:pass@host:5432/fmat_auth`). Si está definida, tiene prioridad sobre `DB_*`. |
| `DB_HOST` / `DB_PORT` / `DB_USER` / `DB_PASSWORD` / `DB_NAME` | String / Integer | Sí¹ | `localhost` / `5432` / `postgres` / `postgres` / `fmat_auth` | Parámetros individuales de conexión, alternativa a `DATABASE_URL`. |
| `JWT_SECRET` | String | Sí | — | Secreto HS256 de alta entropía (mínimo 32 caracteres), el mismo que usa el API Gateway. |
| `REFRESH_TOKEN_TTL_DAYS` | Integer | No | `7` | Días de vigencia del Refresh Token (1 a 14; fuera de rango se usa 7). |
| `CORS_ORIGINS` | String | No | — | Orígenes web adicionales autorizados, separados por coma. Fuera de producción, `localhost`/`127.0.0.1` en cualquier puerto ya están permitidos. |
| `AUTH_RATE_LIMIT` | Integer | No | `10` | Intentos por minuto e IP en login y recuperación de contraseña. |
| `AUTH_IDENTIFIER_RATE_LIMIT` | Integer | No | `10` | Intentos por cuenta (correo o Staff ID) dentro de la ventana; al superarlos la cuenta se bloquea temporalmente. |
| `AUTH_IDENTIFIER_WINDOW_MINUTES` | Integer | No | `15` | Ventana (y duración del bloqueo) en minutos del límite por cuenta. |
| `COOKIE_SECURE` | Boolean | No | `false` | `true` fuerza el atributo `Secure` en la cookie del refresh token aunque la petición llegue por HTTP. Por HTTPS o con `X-Forwarded-Proto: https` ya se marca `Secure`. |
| `TRUST_PROXY` | String | No | — (solo el proxy privado inmediato) | Proxies de confianza para leer `X-Forwarded-For`: `false`, número de saltos o lista de IPs/subredes. |

¹ Se requiere `DATABASE_URL` **o** el conjunto `DB_*`.

**Valores fijos en el código (no configurables por entorno):** algoritmo de firma `HS256`, vida del access token `15m` y audiencia `aud = urn:fmat:restaurant` (`src/common/constants/security.constant.ts`).

---

## Configuración del API Gateway

El **API Gateway** gestiona la ruta perimetral y valida los tokens con el mismo secreto HS256 que usa Auth:

| Variable | Tipo | Obligatoria | Valor por Defecto | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `KONG_PROXY_PORT` | Integer | No | `8000` | Puerto del host donde `docker-compose.yml` publica el proxy de Kong. |
| `KONG_ADMIN_PORT` | Integer | No | `8001` | Puerto de la Admin API, publicado solo en `127.0.0.1`. |
| `JWT_SECRET` | String | Sí | — | Secreto HS256 compartido con Auth-Backend para validar firmas en el Gateway. |
| `JWT_AUDIENCE` | String | No | `urn:fmat:restaurant` | Claim `aud` que exige el plugin `auth-perimeter`. Debe coincidir con la audiencia fija de Auth-Backend. |
| `CORS_ORIGINS` | String | No | `http://localhost:5173,http://localhost:3000` | Orígenes autorizados por el plugin CORS de Kong, separados por coma. |
| `KONG_TRUSTED_IPS` | String | No | `127.0.0.1` | IPs de proxies cuya cabecera `X-Real-IP` se acepta como IP del cliente (el nginx de Auth-Frontend). |
| `AUTH_SERVICE_URL` | String | No | `http://host.docker.internal:4000` | URL interna del servicio de autenticación. |
| `MENU_SERVICE_URL` | String | No | `http://menu-backend:8080` | URL interna del servicio de catálogo y menú. |
| `ORDERS_SERVICE_URL` | String | No | `http://orders-backend:8082` | URL interna del servicio de comandas (POS). |
| `KITCHEN_SERVICE_URL` | String | No | `http://kitchen-backend:8086` | URL interna del servicio de cocina (KDS). |
| `FLOOR_SERVICE_URL` | String | No | `http://floor-backend:8085` | URL interna del servicio de sala y reservaciones. |
| `INVENTORY_SERVICE_URL` | String | No | `http://inventory-backend:3000` | URL interna del servicio de almacén e inventario. |
| `PAYMENTS_SERVICE_URL` | String | No | `http://payments-backend:8084` | URL interna del servicio de caja y facturación. |

Los límites de peticiones (rate limiting) no se configuran por variable de entorno: se definen por grupo de rutas en `config/kong.yml` del repositorio API-Gateway.

---

## Mensajería Asíncrona

Auth **no publica eventos de dominio** ni depende de un broker de mensajería: no hay variable `RABBITMQ_URL`, exchanges, colas ni script de inicialización de RabbitMQ que configurar para este servicio. Los servicios que necesiten datos del personal los consultan en `GET /api/v1/staff` (permiso `staff:view`). Ver OPEN-AUTH-007 en `open.md`.
