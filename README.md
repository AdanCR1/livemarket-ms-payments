# LiveMarket MS Payments

## Propósito

`livemarket-ms-payments` es el microservicio de pagos de LiveMarket. Está
implementado con Hono y TypeScript y se despliega como un Cloudflare Worker.
Administra cuentas bancarias simuladas en BOB, QR de pagos y suscripciones,
transferencias, custodia de pedidos y un outbox de eventos hacia MS4.

La persistencia y las operaciones transaccionales viven principalmente en
Supabase/PostgreSQL. Las funciones RPC ejecutan reglas financieras sensibles,
como el cobro QR, los abonos y la resolución de disputas; este repositorio
documenta el contrato visible del microservicio, no reemplaza la implementación
SQL viva.

## Estructura del proyecto

```text
livemarket-ms-payments/
├── README.md
├── package.json
├── pnpm-lock.yaml
├── tsconfig.json
├── wrangler.jsonc
├── sql/
│   ├── 20261105_payment_outbox_leases.sql
│   ├── 20261105_payment_outbox_leases.rollback.sql
│   ├── 20261106_order_payment_dispatch.sql
│   ├── 20261106_order_payment_dispatch.rollback.sql
│   ├── test_payment_outbox_leases.sql
│   └── test_order_payment_dispatch.sql
├── src/
│   ├── index.ts
│   ├── middleware/
│   │   └── auth.ts
│   ├── routes/
│   │   ├── bank.routes.ts
│   │   ├── escrow.routes.ts
│   │   ├── internal.routes.ts
│   │   ├── plan-check.routes.ts
│   │   ├── profile.routes.ts
│   │   ├── qr.routes.ts
│   │   └── subscriptions.routes.ts
│   ├── services/
│   │   ├── ms4-client.ts
│   │   ├── payment-outbox.ts
│   │   └── payment-proof.ts
│   ├── types/
│   │   └── index.ts
│   └── utils/
│       ├── payment-event.ts
│       └── supabase.ts
└── tests/
    ├── c1-guards.test.mjs
    ├── dispatch.test.mjs
    ├── disputes.schema.json
    ├── logging.test.mjs
    ├── outbox.test.mjs
    ├── read-dispute-schema.mjs
    ├── register-ts.mjs
    └── sql-dispatch.mjs
```

### Responsabilidad por archivo

- **`src/index.ts`**: crea la aplicación Hono, aplica CORS y logging HTTP,
  registra `/health` y monta las rutas funcionales. También ejecuta el
  procesador del outbox mediante el Cron de Cloudflare.
- **`src/middleware/auth.ts`**: valida JWT HS256 emitido por MS1, exige emisor,
  expiración y rol admitido (`B2C`, `B2B` o `DRIVER`) y coloca el actor en el
  contexto Hono.
- **`src/routes/bank.routes.ts`**: crea y consulta cuentas, consulta el ledger,
  recarga saldo demo, protege la tesorería y ejecuta transferencias directas.
- **`src/routes/qr.routes.ts`**: genera obligaciones y QR, permite escanearlos y
  confirma pagos. Valida cotizaciones de pedido con MS4 y aplica las guardas
  financieras antes de suscripciones y pedidos.
- **`src/routes/escrow.routes.ts`**: protege la asociación de QR y las
  operaciones públicas de liquidación. El detalle de custodia se devuelve solo
  al comprador o comercio propietario.
- **`src/routes/internal.routes.ts`**: expone tareas M2M protegidas por
  `X-Internal-Key`, expiraciones, outbox, prueba de pago, reparación de escrow,
  disputas y liquidaciones automáticas.
- **`src/routes/profile.routes.ts`**: devuelve y guarda el QR receptor de una
  cuenta propia. El QR debe pertenecer a la cuenta del usuario y la contraseña
  se reautentica mediante MS1.
- **`src/routes/plan-check.routes.ts`**: permite a consumidores internos verificar
  si una tienda puede aceptar órdenes según su suscripción.
- **`src/routes/subscriptions.routes.ts`**: consulta la suscripción propia y
  pagos de upgrade visibles para una tienda B2B.
- **`src/services/ms4-client.ts`**: centraliza las llamadas a MS4 con timeout,
  rechazo de redirecciones y validación HTTP/JSON.
- **`src/services/payment-outbox.ts`**: reclama eventos con el lease SQL,
  entrega a MS4 y confirma/rechaza cada evento mediante ACK.
- **`src/services/payment-proof.ts`**: verifica que el pago esté confirmado y
  que exista su custodia antes de permitir la prueba o entrega del evento.
- **`src/utils/payment-event.ts`**: normaliza montos a dos posiciones y valida
  la identidad del evento sin cambiar `event_id`.
- **`src/utils/supabase.ts`**: crea el cliente admin y aporta SHA-256 y
  HMAC-SHA-256.
- **`src/types/index.ts`**: define bindings de Cloudflare, actor y contexto Hono.
- **`sql/`**: migraciones y pruebas de leases, ACK y despacho selectivo del
  outbox.
- **`tests/`**: pruebas de guardas C1, outbox, dispatch, logs, SQL y registro
  de módulos TypeScript.

## Requisitos y ejecución

- Node.js y pnpm.
- Proyecto Supabase con las tablas y RPC referenciadas.
- MS1 para validar JWT y reautenticación.
- MS4 accesible para cotización de pedidos y recepción de eventos.
- Variables y secretos configurados en Wrangler.

```sh
pnpm install
pnpm dev --port 8791
pnpm deploy
pnpm cf-typegen
pnpm exec tsc --noEmit
pnpm exec wrangler deploy --dry-run
```

La ejecución local requiere normalmente `.dev.vars` con los secretos privados.
No se deben agregar secretos reales al repositorio.

### Variables de entorno

| Variable | Uso |
|---|---|
| `SUPABASE_URL` | URL del proyecto Supabase. |
| `SUPABASE_SERVICE_ROLE_KEY` | Credencial admin usada por el cliente Supabase. |
| `JWT_SECRET` | Secreto HS256 para validar los JWT emitidos por MS1. |
| `PAYMENT_QR_SECRET` | Secreto HMAC usado para firmar los QR. |
| `PAYMENTS_INTERNAL_KEY` | Clave compartida de endpoints internos y llamadas a MS4. |
| `MS4_URL` | URL base de MS4. |
| `MS4_INTERNAL_KEY` | Declarada en el tipo de entorno; las llamadas actuales usan `PAYMENTS_INTERNAL_KEY`. |
| `MS1_URL` | URL de MS1 para reautenticación y cotización de identidad. |
| `PLATFORM_BANK_ACCOUNT_ID` | ID de la cuenta bancaria que representa la tesorería. |
| `SUBSCRIPTION_PRO_BOB` | Debe ser `59` para habilitar el cobro PRO visible. |
| `PRO_TREASURY_SQL_VERIFIED` | Guarda `true` necesaria para cobro y abono PRO. |
| `ORDER_ESCROW_ATOMIC_VERIFIED` | Guarda `true` necesaria para cobrar pedidos. |
| `ESCROW_AUTO_SETTLEMENT_VERIFIED` | Guarda privada `true` para liquidaciones automáticas. |

## Convenciones de la API

- Las rutas funcionales llevan el prefijo `/api`; `/health` es la excepción.
- Los endpoints JWT requieren `Authorization: Bearer <token>`.
- Las rutas internas requieren `X-Internal-Key: <PAYMENTS_INTERNAL_KEY>`.
- Las respuestas exitosas usan normalmente
  `{ "success": true, "data": ... }`; los errores usan
  `{ "success": false, "error": ... }` o un `code` específico.
- Zod valida los cuerpos y parámetros antes de ejecutar el handler.
- Los montos se manejan en BOB y deben enviarse como cantidades positivas
  cuando representan obligaciones o movimientos.

## Endpoints

### Salud

#### `GET /health`

Sin autenticación. Devuelve `service`, `status: "ok"` y `timestamp` ISO 8601.
No consulta Supabase.

### Cuentas bancarias — `/api/bank`

Todas las rutas requieren JWT válido.

#### `POST /api/bank/account`

Crea la cuenta personal simulada del actor.

| Campo | Tipo | Reglas |
|---|---|---|
| `account_holder` | string | 1–160 caracteres. |
| `account_number` | string | 6–20 caracteres. |
| `pin` | string | 4–6 dígitos numéricos. |
| `initial_balance` | number | Opcional, no negativo; predeterminado `100000`. |

La ruta obtiene el hash con RPC `hash_pin`, inserta la cuenta sin almacenar el
PIN en claro y crea un asiento `DEPOSIT` inicial si el saldo es mayor que cero.
Responde `201` al crear, `500` si falla el hash y `409` si falla la inserción.

#### `GET /api/bank/account`

Devuelve id, número, titular, saldo, moneda y estado de actividad de la cuenta
del usuario. Responde `404` si no existe.

#### `GET /api/bank/transactions`

Devuelve el historial de la cuenta propia con paginación opcional
`?limit=50&offset=0`. El límite máximo es 200. Los tipos de débito conocidos
incluyen `PURCHASE_PAYMENT`, `SUBSCRIPTION_FEE`, `TRANSFER_OUT`, `WITHDRAWAL`
y `ESCROW_HOLD`; los demás tipos se muestran como crédito.

#### `POST /api/bank/account/topup`

| Campo | Tipo | Reglas |
|---|---|---|
| `amount` | number | Positivo. |
| `operation_key` | string | UUID. |

Invoca `credit_demo_balance` con id de cuenta, monto y clave de operación.
Rechaza con `403` si la cuenta es la tesorería. Los errores de la RPC producen
`400`.

#### `POST /api/bank/transfer-direct`

Transfiere desde la cuenta propia hacia otra cuenta. Usa el encabezado opcional
`Idempotency-Key`; si no se envía, se genera un UUID.

| Campo | Tipo | Reglas |
|---|---|---|
| `target_account_id` | string | UUID. |
| `amount` | number | Positivo. |
| `pin` | string | 4–6 caracteres. |

La operación final se delega a `ms6_transfer_direct`, que recibe cuenta origen,
destino, importe, PIN y clave de operación. Rechaza tesorería, cuenta propia,
saldo insuficiente o PIN inválido con contratos específicos de la RPC.

### Pagos QR — `/api/qr`

Todas las rutas requieren JWT.

#### `POST /api/qr/generate`

Genera una obligación y un nuevo QR.

| Campo | Tipo | Reglas |
|---|---|---|
| `purpose` | enum | `ORDER_PAYMENT` o `SUBSCRIPTION_UPGRADE`. |
| `reference_id` | UUID | Pedido o tienda según el propósito. |
| `target_store_id` | UUID | Solo opcional para validar pedidos. |
| `requested_plan` | enum | Solo `PRO` para suscripciones. |
| `amount` | number | Solo permitido según la cotización del pedido. |
| `idempotency_key` | string | 8–200 caracteres. |
| `validity_type` | enum | Esta ruta usa una vigencia dinámica: pedidos hasta 10 minutos y suscripciones 10 minutos. |

Para pedidos consulta MS4, verifica que el usuario sea el comprador y que el
monto, moneda y tienda coincidan con la cotización. Para suscripciones exige
rol B2B, tienda del JWT, plan `PRO` y bindings financieros aprobados. Enterprise
y montos enviados por el cliente son rechazados.

Si la inserción detecta una clave idempotente existente, reutiliza el pago solo
si propósito, referencia, tienda, plan, comprador y monto coinciden. Los QR
`PENDING` anteriores se cancelan y se guarda el hash SHA-256 del nuevo token,
con una firma HMAC sobre `payment_id:amount:raw_token`.

Respuesta `201` con `payment_id`, `qr_token`, monto, moneda, propósito y
expiración. El token original no debe persistirse ni registrarse en logs.

#### `GET /api/qr/scan/:token`

Busca el QR por SHA-256 del token y devuelve estado, datos públicos del pago y
expiración. Un QR vencido se informa como `EXPIRED` sin actualizar su estado
persistido. Responde `404` si no existe.

#### `POST /api/qr/pay`

Acepta `qr_token` y `pin`. Busca la cuenta propia, rechaza tesorería y verifica
la firma HMAC. Ejecuta `execute_qr_payment` con hash del QR, id de cuenta y PIN.

- Suscripción: requiere guardas PRO, moneda BOB y plan `PRO`.
- Pedido: requiere `ORDER_ESCROW_ATOMIC_VERIFIED=true` y revalida el pedido con
  MS4 antes del débito.
- Después del RPC, verifica la custodia persistida. Si falta, responde
  `503 ESCROW_PENDING_RECONCILIATION` sin volver a cobrar.
- Para pedidos agendan la reparación/entrega del outbox mediante `waitUntil`.

Los errores RPC producen `400`; una respuesta lógica fallida puede devolver su
`code` y el estado `400`.

### Perfil y QR receptor — `/api/profile`

Todas las rutas requieren JWT.

#### `GET /api/profile/receiving-qr`

Devuelve la cuenta propia y el QR receptor persistido. Si no existe cuenta o QR,
devuelve `account: null` o `qr_payload: null`.

#### `PUT /api/profile/receiving-qr`

| Campo | Tipo | Reglas |
|---|---|---|
| `email` | string | Email válido. |
| `password` | string | Contraseña no vacía, máximo 256. |
| `qr_payload` | string | QR compatible `MC-ACC-<UUID>-...`, 45–1024 caracteres. |

Reautentica las credenciales contra MS1 y exige que `user_id` coincida con el
JWT. También verifica que el id del QR coincida con la cuenta activa del usuario.
Guarda el QR con control de versión por `owner_user_id`.

### Suscripciones — `/api/subscriptions`

Todas las rutas requieren JWT B2B con `store_id`.

#### `GET /api/subscriptions/me`

Devuelve la suscripción propia, estado, vigencia, posibilidad de aceptar órdenes
y tarifa visible. Solo expone PRO como Bs 59 cuando
`SUBSCRIPTION_PRO_BOB` es exactamente `"59"`; Enterprise se informa como no
habilitada. Responde `403` a B2C y roles sin tienda.

#### `GET /api/subscriptions/payments/:id`

Devuelve un pago de `SUBSCRIPTION_UPGRADE` solo si el id coincide y
`reference_id` pertenece a la tienda del JWT. Responde `400` ante id inválido,
`404` ante pago ajeno o inexistente y `503` ante error de Supabase.

### Comprobación interna de plan — `/api/internal/store-plan`

Todas las rutas requieren `X-Internal-Key`.

#### `GET /api/internal/store-plan/:storeId`

Valida el UUID y consulta `store_subscriptions`. Devuelve si la tienda puede
aceptar órdenes según plan `PRO`/`ENTERPRISE` y vigencia activa o trial vigente.

### Custodia — `/api/escrow`

Todas las rutas requieren JWT.

#### `POST /api/escrow/bind-qr`

Responde `503`. La asociación requiere destino bancario verificado e inmutable.

#### `GET /api/escrow/detail/:order_id`

Solo devuelve custodias cuyo `customer_id` corresponde al actor B2C o cuyo
`store_id` corresponde al actor B2B. No expone datos bancarios internos.

#### `POST /api/escrow/settle`

Responde `403` a toda sesión de usuario. Las liquidaciones públicas están
deshabilitadas.

### Operaciones internas — `/api/internal`

Todas las rutas requieren `X-Internal-Key` igual a `PAYMENTS_INTERNAL_KEY`.
Las claves ausentes o incorrectas producen `401`.

#### `POST /api/internal/expire`

Sin cuerpo. Ejecuta `expire_ms6_records` y devuelve el resultado o `500`.

#### `POST /api/internal/process-outbox`

Acepta cuerpo vacío o una selección estricta:

| Campo | Tipo |
|---|---|
| `payment_id` | UUID opcional |
| `outbox_id` | UUID opcional |

Reclama como máximo cinco eventos mediante
`ms6_claim_order_payment_events_v3`, entrega a MS4 y confirma con
`ms6_ack_payment_event_v2`. Responde:

```json
{
  "success": true,
  "claimed": 1,
  "sent": 1,
  "failed": 0,
  "ack_failed": 0
}
```

Si falla la reclamación responde `503 OUTBOX_CLAIM_UNAVAILABLE`. Fallos de
entrega o ACK devuelven `503` con sus contadores. Los filtros inválidos producen
`400` y no pueden combinar `payment_id` y `outbox_id`.

#### `GET /api/internal/payments/:id/proof`

Valida el UUID y devuelve la prueba persistida de un pago confirmado:
id, orden, tienda, importe, moneda, estado y `paid_at`. Exige también una fila
de custodia; si no está disponible responde `503 PAYMENT_PROOF_UNAVAILABLE`.

#### `POST /api/internal/escrow/reconcile-paid`

Sin cobro nuevo ni cambio directo del estado del pedido. Busca pagos de pedido
confirmados sin custodia y repara hasta 50 filas consultando la identidad del
comprador en MS4. Devuelve `checked`, `repaired` y `failed`.

#### `POST /api/internal/escrow/delivered`

Responde `503`. La llegada no acredita recepción ni inicia cobros.

#### `POST /api/internal/escrow/dispute`

Requiere `order_id` y `action: "FREEZE"`; `reason` es opcional.

Invoca `resolve_escrow_dispute` y usa `reason` o
`Disputa reportada por el comprador`. Responde `400` ante campos, RPC o resultado
lógico inválidos.

#### `POST /api/internal/escrow/process-settlements`

Requiere `ESCROW_AUTO_SETTLEMENT_VERIFIED=true`; de lo contrario responde
`503 Liquidación automática deshabilitada`.

Consulta custodias `TIMING_OUT` con `release_due_at` vencido y ejecuta
`resolve_escrow_dispute` con `RELEASE_TO_SELLER` por cada una. Responde
`{ "success": true, "settled": N }`.

## Algoritmos y flujos principales

### Idempotencia QR

La clave `idempotency_key` identifica la obligación creada. Si ya existe, el
servicio reutiliza el pago solo cuando todos los datos equivalentes coinciden;
en caso contrario rechaza la ambigüedad con `409`. Un pago `PAID` no puede
generar un nuevo QR.

### Protección del token QR

El token combina UUID y timestamp. Se guarda su SHA-256 y una firma HMAC sobre
`payment_id:amount:raw_token`. La ejecución financiera final queda en
`execute_qr_payment` de Supabase. El texto del token no se escribe en logs.

### Outbox de pago

La migración v2 añade `claim_token` y RPC de claim/ACK. Un claim usa
`SKIP LOCKED`, incrementa intentos y asigna un lease de dos minutos.
El ACK solo es válido con el token que reclamó el evento. El éxito marca
`SENT`; el rechazo aplica backoff exponencial.

La migración v3 añade filtros selectivos por pago/outbox y una política
`automatic_since`, de forma que el Cron automático no despacha eventos históricos
anteriores al corte. Pagos y suscripciones pueden seleccionarse explícitamente,
pero solo se consideran eventos `PAYMENT_SUCCEEDED` destinados a `MS4`.

El Cron configurado en `wrangler.jsonc` ejecuta `dispatchPaymentOutbox` una vez
por minuto. Las entregas realizadas inmediatamente después de pagar y el Cron
comparten este mismo procesador.

### Custodia de pedidos

El cobro público de pedidos permanece protegido por
`ORDER_ESCROW_ATOMIC_VERIFIED=true`. Después del RPC, la API exige una fila de
custodia. Si falta, responde reconciliación pendiente. El reparador interno
puede crear la fila para pagos confirmados mediante el endpoint específico,
sin cobrar nuevamente.

La asociación de QR receptor, llegada, liquidación pública y liquidación
automática no se consideran aprobadas por estar implementadas como rutas:
dependen de sus guardas y de la operación SQL viva.

## Migraciones SQL

1. Aplicar primero `20261105_payment_outbox_leases.sql` en DEV.
2. Probar lease, ACK, backoff y aislamiento con
   `test_payment_outbox_leases.sql`.
3. Instalar `20261106_order_payment_dispatch.sql` solo después de la v2.
4. Ejecutar `test_order_payment_dispatch.sql` en una base aislada y vacía.

Las migraciones no despachan ni modifican eventos históricos por sí mismas.
Antes de promoción: detener consumidores antiguos, probar el esquema y revisar
eventos pendientes.

Para rollback, detener jobs y esperar o resolver leases activas. Aplicar los
archivos `.rollback.sql` correspondientes y restaurar el Worker. Los rollbacks
no modifican pagos, saldos ni eventos manualmente.

## Pruebas

```sh
# Tipado
pnpm exec tsc --noEmit

# Pruebas unitarias
node --import ./tests/register-ts.mjs --test tests/outbox.test.mjs tests/logging.test.mjs
node --import ./tests/register-ts.mjs --test tests/dispatch.test.mjs

# Guardas C1 contra Worker local
pnpm dev --port 8791
pnpm exec node --env-file=.dev.vars --test tests/c1-guards.test.mjs

# Deploy de comprobación
pnpm exec wrangler deploy --dry-run

# SQL aislado
node --import ./tests/register-ts.mjs tests/sql-dispatch.mjs
```

`c1-guards.test.mjs` debe ejecutarse con un Worker local y variables DEV.
`sql-dispatch.mjs` usa PGlite y aplica los SQL solo sobre una base temporal.

## Guardas financieras activas

- Recarga, transferencia y pago QR rechazan la cuenta configurada como tesorería.
- Cobro QR Enterprise no está habilitado.
- Cobro PRO exige configuración exacta, vínculo con tesorería y SQL verificado.
- Cobro de pedidos exige verificación atómica de custodia.
- Resolución pública de escrow responde `403`.
- Asociación de QR receptor de custodia responde `503`.
- Llegada de producto no acredita recepción.
- Liquidación automática exige su binding privado explícito.
- Solo disputa `FREEZE` está admitida por la ruta interna.
- El outbox verifica entrega lógica, ACK válido y prueba persistida antes de
  confirmar el envío.

Estas guardas no sustituyen auditoría financiera ni migraciones aprobadas.

## Dependencias externas y límites

- Supabase/PostgreSQL: `bank_accounts`, `bank_transactions`,
  `user_receiving_qrs`, `payments`, `payment_qrs`, `escrow_settlements`,
  `store_subscriptions` y `payment_outbox`.
- RPC principales: `hash_pin`, `credit_demo_balance`, `ms6_transfer_direct`,
  `execute_qr_payment`, `expire_ms6_records`, `resolve_escrow_dispute`,
  `ms6_claim_order_payment_events_v3` y `ms6_ack_payment_event_v2`.
- MS1: emisión y verificación JWT, reautenticación.
- MS4: cotización de pedidos y recepción de eventos internos.
- Este repositorio no contiene la aplicación MS4/MS1 ni la definición SQL viva
  de todas sus funciones y políticas RLS.
