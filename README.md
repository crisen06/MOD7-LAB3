# MOD7-LAB3 — Rate Limiting y Autorización AWS_IAM en API Gateway

**Instructor:** Miguel Leyva

---

## 1. Objetivo y Alcance

### Objetivo

Implementar una estrategia de **Rate Limiting** y **Autorización AWS_IAM** sobre una API REST en AWS API Gateway, utilizando **Usage Plans**, **API Keys**, **Throttling** y **firma SigV4** para controlar, autenticar y limitar el consumo de una API de consulta de pólizas de seguros.

El alumno experimentará de forma práctica cómo AWS API Gateway protege una API con **doble capa de seguridad**: autenticación IAM (quién eres) + API Key con Rate Limiting (cuánto puedes consumir).

### Alcance

Al finalizar el laboratorio, el alumno habrá implementado:

| Concepto | Descripción |
|---|---|
| **Rate Limiting** | Mecanismo que restringe la cantidad de requests que un cliente puede realizar en un periodo de tiempo. Protege al backend de sobrecargas y abuso. |
| **Usage Plan** | Recurso de API Gateway que define **quién** puede acceder a **qué stages** de una API, con qué **límites de throttle** (rate/burst) y **quota** (requests por día/semana/mes). |
| **API Key** | Identificador alfanumérico único asignado a un cliente. Se envía en el header `x-api-key`. Permite a API Gateway **identificar** al consumidor y aplicar el Usage Plan correspondiente. |
| **Throttling** | Control de velocidad: **Rate** = requests sostenidos por segundo. **Burst** = pico máximo instantáneo permitido antes de aplicar throttle. |
| **Quota** | Límite total de requests permitidos en un periodo (día, semana o mes). Una vez alcanzado, se rechaza con `429`. |
| **AWS_IAM Authorization** | Mecanismo de autorización que requiere que cada request esté **firmado con credenciales IAM** (Access Key + Secret Key + Session Token) usando el protocolo **AWS Signature Version 4 (SigV4)**. Garantiza que solo usuarios autenticados de AWS puedan invocar la API. |
| **AWS SigV4** | Protocolo de firma de AWS. Postman lo soporta nativamente como tipo de autorización **AWS Signature**. Firma cada request con las credenciales IAM para que API Gateway pueda verificar la identidad del llamante. |
| **HTTP 403** | Respuesta cuando un request **no incluye** credenciales IAM válidas o no incluye API Key. |
| **HTTP 429** | Respuesta **Too Many Requests** cuando el cliente excede el rate limit o la quota del Usage Plan. |

### Qué aprenderá el alumno

- Configurar **autorización AWS_IAM** en un método de API Gateway.
- Obtener las credenciales temporales (**Access Key**, **Secret Key**, **Session Token**) desde AWS Academy.
- Configurar **AWS Signature** en Postman para firmar requests con SigV4.
- Comprender la diferencia entre **Throttling** (velocidad) y **Quota** (volumen total).
- Crear y configurar un **Usage Plan** con rate, burst y quota.
- Generar una **API Key** y asociarla a un Usage Plan y Stage.
- Provocar y observar respuestas **403 Forbidden** y **429 Too Many Requests** usando Postman.
- Entender la **doble capa de seguridad**: IAM (autenticación) + API Key (identificación + rate limiting).

---

## 2. El Problema — Caso de Empresa

### AS-IS: Seguros ProtecPlan — API sin control de consumo ni autenticación

La aseguradora **Seguros ProtecPlan** expone una API REST de consulta de pólizas a **3 socios comerciales** (brokers de seguros). La API fue desplegada en **API Gateway + Lambda** hace 6 meses.

**Situación actual:**

![img1](img1.png)

**Problemas detectados:**

| # | Problema | Impacto |
|---|---------|---------|
| 1 | **Sin autenticación** — No hay validación de identidad del llamante | Cualquier persona con la URL consume la API |
| 2 | **Sin API Keys** — No hay identificación de clientes | Imposible diferenciar quién llama |
| 3 | **Sin Rate Limiting** — No hay límite de requests por segundo | Un script de Broker B generó 500,000 requests en 1 hora |
| 4 | **Sin Quotas** — No hay límite de consumo mensual | Los costos de Lambda se triplicaron en un mes |
| 5 | **Sin diferenciación** — Todos los brokers tienen el mismo acceso | No pueden ofrecer un plan Premium vs Básico |
| 6 | **Sin visibilidad** — No saben quién consume más | Imposible hacer chargeback ni reportes por cliente |

---

## 3. Prerrequisitos

| Elemento | Detalle |
|----------|---------|
| **Cuenta AWS** | AWS Academy Learner Lab (Associate Services) |
| **Región** | `us-east-1` (N. Virginia) |
| **Rol Lambda** | `LabRole` (pre-existente en AWS Academy) |
| **Runtime** | Python 3.14 |
| **Herramienta de prueba** | [Postman](https://www.postman.com/downloads/) instalado en tu máquina |

---

## 4. Arquitectura


### TO-BE: API protegida con Autorización IAM, Rate Limiting y API Keys

**Solución propuesta — Triple capa de seguridad:**

![img2](img2.png)

**Beneficios:**

| # | Beneficio | Detalle |
|---|----------|---------|
| 1 | **Autenticación** | Solo usuarios IAM autorizados pueden invocar la API (firma SigV4) |
| 2 | **Identificación** | Cada broker tiene su propia API Key |
| 3 | **Control de velocidad** | Rate Limiting previene abuso de requests por segundo |
| 4 | **Control de volumen** | Quotas limitan el consumo diario/mensual |
| 5 | **Diferenciación** | Planes Básico y Premium con límites distintos |
| 6 | **Visibilidad** | Métricas por API Key en CloudWatch |
| 7 | **Protección de costos** | Lambda no recibe más requests de los permitidos |

---

### Escenarios de Prueba

| # | Firma SigV4 | Header `x-api-key` | Rate | Resultado |
|---|-------------|-------------------|------|-----------|
| 1 | ❌ Sin firma | ❌ Sin key | — | **403** `Missing Authentication Token` |
| 2 | ✅ Con firma | ❌ Sin key | — | **403** `Forbidden` |
| 3 | ❌ Sin firma | ✅ Con key | — | **403** `Missing Authentication Token` |
| 4 | ✅ Con firma | ✅ Con key | Dentro del límite | **200 OK** + datos |
| 5 | ✅ Con firma | ✅ Con key | > 1 req/seg | **429** `Too Many Requests` |
| 6 | ✅ Con firma | ✅ Con key | Quota agotada | **429** `Limit Exceeded` |

---

## 5. Laboratorio Guiado

> 📘 Todo el laboratorio se realiza desde la **consola web de AWS** y **Postman**.

---

### Fase 1 — Configuración Inicial

#### Paso 1.1 — Iniciar el Laboratorio

1. Accede a tu **AWS Academy Learner Lab**.
2. Haz clic en **▶ Start Lab** y espera a que el indicador cambie a 🟢 **verde**.
3. Haz clic en **AWS** (enlace verde) para abrir la consola de AWS.

#### Paso 1.2 — Verificar Región

1. En la esquina superior derecha de la consola, verifica que estás en la región **N. Virginia (`us-east-1`)**.
2. Si no es así, haz clic en el selector de región y selecciona **US East (N. Virginia) us-east-1**.

#### Paso 1.3 — Obtener Credenciales de AWS Academy

Necesitarás las credenciales temporales de tu cuenta para configurar Postman más adelante.

1. Regresa a la pestaña del **Learner Lab** (donde presionaste Start Lab).
2. Haz clic en el botón **AWS Details** (junto a Start Lab).
3. En la sección **AWS CLI**, haz clic en **Show**.
4. Copia y guarda los **3 valores** que aparecen:

```
[default]
aws_access_key_id=ASIAXXXXXXXXXXXXXXXX
aws_secret_access_key=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
aws_session_token=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx...muy largo...
```

| Credencial | Descripción | Ejemplo |
|------------|-------------|---------|
| **aws_access_key_id** | Identificador de la clave de acceso | `ASIAXXXXXXXXXXXXXXXX` |
| **aws_secret_access_key** | Clave secreta para firmar requests | `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx` |
| **aws_session_token** | Token de sesión temporal (obligatorio en AWS Academy) | Cadena muy larga |

> ⚠️ **IMPORTANTE:** Estas credenciales son **temporales** y cambian cada vez que inicias una nueva sesión del lab. Si tu sesión expira y presionas Start Lab nuevamente, deberás **copiar las credenciales nuevamente**.

> 📘 **¿Por qué necesitamos estas credenciales?** API Gateway con autorización `AWS_IAM` requiere que cada request esté firmado con el protocolo **AWS Signature Version 4 (SigV4)**. Postman usa estas credenciales para generar la firma automáticamente.

---

### Fase 2 — Crear la Función Lambda (Backend)

#### Paso 2.1 — Acceder a Lambda

1. En la barra de búsqueda superior, escribe **Lambda** y selecciona el servicio **Lambda**.
2. Haz clic en **Create function**.

#### Paso 2.2 — Configurar la Función

Completa los siguientes campos:

| Campo | Valor |
|-------|-------|
| Opción | **Author from scratch** |
| Function name | `funcion-poliza` |
| Runtime | **Python 3.14** |
| Architecture | **x86_64** |

3. Expande la sección **Additional Settings > Custom execution role > edit**:

| Campo | Valor |
|-------|-------|
| Execution role | **Execution Role** |
| Existing role | `LabRole` |

4. Haz clic en **Create function**.

#### Paso 2.3 — Agregar el Código

1. En la sección **Code source**, reemplaza **todo** el contenido del archivo `lambda_function.py` con el siguiente código:

```python
import json


def lambda_handler(event, context):
    """
    Seguros ProtecPlan - API de consulta de polizas.
    Retorna una lista de polizas de ejemplo.
    """
    polizas = [
        {
            "id": "POL-001",
            "cliente": "Juan Perez",
            "tipo_cobertura": "vehicular",
            "estado": "activa",
            "prima_mensual": 150.00
        },
        {
            "id": "POL-002",
            "cliente": "Maria Lopez",
            "tipo_cobertura": "salud",
            "estado": "activa",
            "prima_mensual": 220.00
        },
        {
            "id": "POL-003",
            "cliente": "Carlos Garcia",
            "tipo_cobertura": "vida",
            "estado": "suspendida",
            "prima_mensual": 300.00
        }
    ]

    return {
        "statusCode": 200,
        "headers": {
            "Content-Type": "application/json",
            "X-Request-Id": context.aws_request_id
        },
        "body": json.dumps({
            "message": "OK",
            "total": len(polizas),
            "data": polizas
        })
    }
```

2. Haz clic en **Deploy** (botón naranja).

#### Paso 2.4 — Probar la Función

1. Haz clic en la pestaña **Test**.
2. En **Event name**, escribe: `test-basico`.
3. En el body del evento, deja el JSON por defecto o escribe `{}`.
4. Haz clic en **Test**.
5. Verifica que el resultado muestre **Status: 200** y el JSON con las 3 pólizas.

> ✅ **Checkpoint:** Deberías ver un response con `"message": "OK"` y `"total": 3`.

---

### Fase 3 — Crear la REST API en API Gateway

#### Paso 3.1 — Acceder a API Gateway

1. En la barra de búsqueda superior, escribe **API Gateway** y selecciona el servicio.
2. Haz clic en **Create API**.

#### Paso 3.2 — Seleccionar tipo REST API

> ⚠️ **IMPORTANTE:** Debes seleccionar **REST API**, NO "HTTP API". Los Usage Plans, API Keys y la autorización AWS_IAM en la consola **solo están disponibles en REST API**.

1. Busca la tarjeta **REST API** (la que dice "REST API" sin la etiqueta "private").
2. Haz clic en **Build**.

#### Paso 3.3 — Configurar la API

| Campo | Valor |
|-------|-------|
| API name | `api-polizas` |
| API endpoint type | **Regional** |
| Description | `API de consulta de polizas - Seguros ProtecPlan` |

3. Haz clic en **Create API**.

#### Paso 3.4 — Crear el Recurso `/polizas`

1. En el panel izquierdo, asegúrate de tener seleccionado el recurso raíz `/`.
2. Haz clic en **Create resource**.
3. Completa:

| Campo | Valor |
|-------|-------|
| Resource name | `polizas` |

4. Haz clic en **Create resource**.

#### Paso 3.5 — Crear el Método GET

1. Selecciona el recurso `/polizas` que acabas de crear.
2. Haz clic en **Create method**.
3. Completa:

| Campo | Valor |
|-------|-------|
| Method type | **GET** |
| Integration type | **Lambda function** |
| Lambda proxy integration | ✅ **Activado** |
| Lambda region | `us-east-1` |
| Lambda function | `funcion-poliza` |

4. Haz clic en **Create method**.

> ✅ **Checkpoint:** Deberías ver el recurso `/polizas` con el método `GET` configurado.

---

### Fase 4 — Configurar Autorización AWS_IAM, API Key Required y Desplegar

#### Paso 4.1 — Configurar Autorización AWS_IAM

1. Selecciona el método **GET** bajo `/polizas`.
2. En la pestaña **Method request**, haz clic en **Edit**.
3. En el campo **Authorization**, selecciona **`AWS IAM`** del dropdown.

> 📘 **¿Qué hace esto?** Al seleccionar `AWS IAM`, API Gateway exigirá que cada request entrante esté **firmado con credenciales IAM válidas** usando el protocolo SigV4. Si el request no incluye la firma, retornará **403** con el mensaje `Missing Authentication Token`.

#### Paso 4.2 — Requerir API Key en el Método

4. En el mismo formulario de edición, cambia el campo **API key required** a **`true`**.
5. Haz clic en **Save**.

> 📘 **Doble capa:** Ahora el método tiene **dos protecciones simultáneas**: la firma IAM (autenticación) y la API Key (identificación + rate limiting). Ambas deben estar presentes para que el request sea exitoso.

**Resumen de la configuración del método:**

| Campo | Valor |
|-------|-------|
| Authorization | **AWS IAM** |
| API key required | **true** |

#### Paso 4.3 — Desplegar la API

1. Haz clic en **Deploy API** (botón en la parte superior).
2. Completa:

| Campo | Valor |
|-------|-------|
| Stage | **\*New stage\*** |
| Stage name | `prod` |

3. Haz clic en **Deploy**.

#### Paso 4.4 — Copiar la URL de Invocación

1. En la sección **Stage details**, copia la **Invoke URL**. Tendrá un formato similar a:

```
https://xxxxxxxxxx.execute-api.us-east-1.amazonaws.com/prod
```

2. **Guarda esta URL**, la necesitarás para las pruebas en Postman.

> ✅ **Checkpoint:** Tienes la URL desplegada. Si la pruebas ahora desde el navegador agregando `/polizas` al final, deberías recibir `{"message":"Missing Authentication Token"}` porque no estás enviando firma SigV4.

---

### Fase 5 — Crear Usage Plan y API Key

Esta es la fase donde implementamos el **Rate Limiting**.

#### Paso 5.1 — Crear el Usage Plan

1. En el menú lateral izquierdo de API Gateway, haz clic en **Usage plans**.
2. Haz clic en **Create usage plan**.
3. Completa:

| Campo | Valor |
|-------|-------|
| Name | `plan-basico` |
| Description | `Plan basico - Rate limiting agresivo para demo` |
| **Throttling** | |
| Rate | `1` (requests por segundo) |
| Burst | `1` (máximo instantáneo) |
| **Quota** | |
| Requests | `10` |
| Per | **Day** |

4. Haz clic en **Create usage plan**.

> 📘 **¿Por qué valores tan bajos?** Configuramos rate=1 y quota=10 para que sea **fácil provocar el error 429** durante las pruebas. En producción, los valores serían mucho más altos (ej: rate=100, quota=50,000/mes).

> ⚠️ **Nota:** AWS documenta que los throttling y quotas de Usage Plans se aplican en modo **best-effort**. Esto significa que podrías recibir 1-2 requests adicionales antes de ver el 429.

#### Paso 5.2 — Asociar el Stage al Usage Plan

1. Dentro del usage plan `plan-basico`, haz clic en la pestaña **Associated stages**.
2. Haz clic en **Add stage**.
3. Completa:

| Campo | Valor |
|-------|-------|
| API | `api-polizas` |
| Stage | `prod` |

4. Haz clic en **Add to usage plan**.

> ✅ **Checkpoint:** El usage plan `plan-basico` ahora está vinculado al stage `prod` de `api-polizas`.

#### Paso 5.3 — Crear la API Key

1. En el menú lateral izquierdo, haz clic en **API keys**.
2. Haz clic en **Create API key**.
3. Completa:

| Campo | Valor |
|-------|-------|
| Name | `key-basico` |
| Description | `API Key para Broker A - Plan Basico` |
| API key | **Auto Generate** |

4. Haz clic en **Save**.
5. Haz clic en **Show** para ver el valor de la API Key generada.
6. **Copia el valor de la API Key** y guárdalo. Ejemplo:

```
AbCdEfGhIj1234567890KlMnOpQrSt
```

#### Paso 5.4 — Asociar la API Key al Usage Plan

1. Regresa a **Usage plans** (menú lateral izquierdo).
2. Haz clic en `plan-basico`.
3. Haz clic en la pestaña **Associated API keys**.
4. Haz clic en **Add API key**.
5. Selecciona `key-basico`.
6. Haz clic en **Add API key**.

> ✅ **Checkpoint:** La cadena está completa: **AWS_IAM** + **API Key** → **Usage Plan** → **Stage** → **API + Método**.

**Resumen de la configuración:**

![img3](img3.png)

---

### Fase 6 — Pruebas en Postman

Abre **Postman** en tu máquina local.

#### Paso 6.1 — Prueba 1: Request SIN firma SigV4 ni API Key → 403

1. Crea un nuevo **Request** en Postman.
2. Configura:

| Campo | Valor |
|-------|-------|
| Method | **GET** |
| URL | `https://xxxxxxxxxx.execute-api.us-east-1.amazonaws.com/prod/polizas` |

> ⚠️ Reemplaza `xxxxxxxxxx` con el ID de tu API o pega la URL de tu API Completo.

3. En la pestaña **Authorization**, asegúrate de que esté en **No Auth**.
4. **No agregues ningún header.**
5. Haz clic en **Send**.

**Resultado esperado:**

```json
{
    "message": "Missing Authentication Token"
}
```

| Campo | Valor |
|-------|-------|
| Status | **403 Forbidden** |
| Motivo | No se envió la firma SigV4 (falla la CAPA 1: autenticación IAM) |

> ✅ **Checkpoint:** La API rechaza correctamente los requests sin credenciales IAM.

---

#### Paso 6.2 — Configurar AWS Signature en Postman

Ahora configuraremos Postman para que firme automáticamente los requests con tus credenciales de AWS Academy.

1. En el mismo request, ve a la pestaña **Authorization**.
2. En el dropdown **Auth Type**, selecciona **AWS Signature**.
3. Completa los campos con las credenciales que copiaste en el **Paso 1.3**:

| Campo | Valor |
|-------|-------|
| **AccessKey** | Pega tu `aws_access_key_id` |
| **SecretKey** | Pega tu `aws_secret_access_key` |
| **AWS Region** | `us-east-1` |
| **Service Name** | `execute-api` |

4. Expande la sección **Advanced configuration**:

| Campo | Valor |
|-------|-------|
| **Session Token** | Pega tu `aws_session_token` (la cadena larga) |

> ⚠️ **IMPORTANTE:** En AWS Academy, las credenciales son **temporales** y siempre incluyen un **Session Token**. Si no lo agregas, recibirás un error de autenticación.

> 📘 **¿Qué hace Postman con esto?** Postman usa estas credenciales para calcular una firma **HMAC-SHA256** según el protocolo AWS SigV4, y la agrega automáticamente como header `Authorization` en cada request. API Gateway valida esta firma para confirmar tu identidad.

---

#### Paso 6.3 — Prueba 2: Con firma SigV4 pero SIN API Key → 403

1. Con la autorización **AWS Signature** configurada (paso anterior).
2. **No agregues** el header `x-api-key` todavía.
3. Haz clic en **Send**.

**Resultado esperado:**

```json
{
    "message": "Forbidden"
}
```

| Campo | Valor |
|-------|-------|
| Status | **403 Forbidden** |
| Motivo | La firma SigV4 es válida (CAPA 1 ✅), pero falta el header `x-api-key` (CAPA 2 ❌) |

> 📘 **Observa la diferencia:** El mensaje cambió de `Missing Authentication Token` a `Forbidden`. Esto confirma que la autenticación IAM **pasó correctamente**, pero la API Key es requerida y no fue enviada.

> ✅ **Checkpoint:** La doble capa funciona — pasó la autenticación IAM pero falta la API Key.

---

#### Paso 6.4 — Prueba 3: Con firma SigV4 + API Key → 200

1. Con la autorización **AWS Signature** configurada.
2. Ve a la pestaña **Headers**.
3. Agrega un nuevo header:

| Key | Value |
|-----|-------|
| `x-api-key` | `(pega aquí tu API Key copiada en el Paso 5.3)` |

4. Haz clic en **Send**.

**Resultado esperado:**

```json
{
    "message": "OK",
    "total": 3,
    "data": [
        {
            "id": "POL-001",
            "cliente": "Juan Perez",
            "tipo_cobertura": "vehicular",
            "estado": "activa",
            "prima_mensual": 150.0
        },
        ...
    ]
}
```

| Campo | Valor |
|-------|-------|
| Status | **200 OK** |
| Motivo | Firma SigV4 válida (CAPA 1 ✅) + API Key válida y dentro del rate limit (CAPA 2 ✅) |

> ✅ **Checkpoint:** La API responde correctamente con la lista de pólizas. ¡Ambas capas de seguridad fueron superadas!

---

#### Paso 6.5 — Prueba 4: Ráfaga de Requests → 429

Ahora provocaremos el **Rate Limiting**. Como configuramos rate=1 y burst=1, al enviar requests rápidamente deberíamos recibir el error **429 Too Many Requests**.

**Opción A — Manual (rápido):**

1. Con la autorización AWS Signature y el header `x-api-key` configurados, haz clic en **Send** repetidamente lo más rápido posible (al menos 5-6 veces seguidas).
2. En alguno de los requests deberías ver:

```json
{
    "message": "Too Many Requests"
}
```

| Campo | Valor |
|-------|-------|
| Status | **429 Too Many Requests** |
| Motivo | Se excedió el rate limit de 1 req/seg |

---

#### Paso 6.6 — Prueba 5: Exceder la Quota Diaria → 429

Si ya realizaste más de 10 requests exitosos (200 OK), la **quota diaria** de 10 requests se habrá agotado.

1. Envía un request más con la firma SigV4 y el header `x-api-key`.
2. Deberías recibir:

```json
{
    "message": "Limit Exceeded"
}
```

| Campo | Valor |
|-------|-------|
| Status | **429 Too Many Requests** |
| Motivo | Se excedió la quota diaria de 10 requests |

> 📘 **Diferencia clave:** El throttle (rate) limita la **velocidad** (requests por segundo). La quota limita el **volumen total** (requests por día). Ambos retornan 429 pero por razones distintas.

---

## 6. Laboratorio Propuesto — Reto: Plan Premium para Broker C

Ahora que ya implementaste el **plan-basico** paso a paso, es momento de aplicar lo aprendido de forma autónoma.

### Contexto del Reto

El gerente comercial de **Seguros ProtecPlan** solicita habilitar un segundo nivel de servicio para el **Broker C**, un socio estratégico que requiere mayor capacidad de consumo. Debes crear un **Plan Premium** con límites superiores y una nueva API Key exclusiva para este broker.

Rate: 5 req/seg
Burst: 10
Quota: 50 req/día

---

### Tareas a Realizar

Completa las siguientes tareas. Usa como referencia lo que aprendiste en las Fases 5 y 6.

#### Tarea 1 — Crear el Usage Plan Premium

Crea un nuevo Usage Plan con las siguientes características:

| Campo | Valor |
|-------|-------|
| Nombre | `plan-premium` |
| Descripción | `Plan premium para Broker C - Mayor capacidad` |
| Rate | `5` requests por segundo |
| Burst | `10` |
| Quota | `50` requests por **Day** |

> 💡 **Pista:** Recuerda que después de crear el plan, debes asociarlo al mismo **stage** `prod` de `api-polizas`.

#### Tarea 2 — Crear la API Key Premium

Genera una nueva API Key exclusiva para el Broker C:

| Campo | Valor |
|-------|-------|
| Nombre | `key-premium` |
| Descripción | `API Key para Broker C - Plan Premium` |
| Generación | Auto Generate |

> 💡 **Pista:** No olvides **asociar** esta nueva key al `plan-premium`. Recuerda dónde se hace esta asociación (pestaña Associated API keys dentro del Usage Plan).

> ⚠️ **Importante:** Copia y guarda el valor de la nueva API Key, la necesitarás para las pruebas.

#### Tarea 3 — Probar en Postman: Premium

El objetivo es evidenciar la **diferencia de comportamiento** entre ambos planes. Realiza las siguientes pruebas:

> 💡 **Pista:** Mantén la configuración de **AWS Signature** del Paso 6.2. Solo necesitas cambiar el header `x-api-key` entre pruebas.

**Prueba — Ráfaga con `key-premium`:**

1. Cambia el header `x-api-key` al valor de `key-premium`.
2. Envía la misma ráfaga de requests (15 iteraciones, delay 0 ms).
3. Anota cuántos retornan **200** y cuántos **429**.

> 💡 **Pista:** Deberías notar que con `key-premium` pasan **significativamente más** requests exitosos antes de recibir el primer 429, gracias al rate=5 y burst=10.

---

## 7. Limpieza de Recursos

> ⚠️ **IMPORTANTE:** Elimina los recursos en el orden indicado para evitar errores de dependencia. Incluye los recursos del **reto propuesto** si los creaste.

### Paso 7.1 — Eliminar API Keys

1. Ve a **API Gateway** → **API keys**.
2. Selecciona `key-basico` → **Actions** → **Delete** → Confirmar.
3. Si creaste `key-premium`: Selecciona `key-premium` → **Actions** → **Delete** → Confirmar.

### Paso 7.2 — Eliminar Usage Plans

1. Ve a **Usage plans**.
2. Para cada plan (`plan-basico` y `plan-premium` si existe):
   - Primero, elimina el **Associated stage** (pestaña Associated stages → selecciona → Remove).
   - Luego, elimina el usage plan: **Actions** → **Delete usage plan** → Confirmar.

### Paso 7.3 — Eliminar la API

1. Ve a **APIs** en el menú lateral.
2. Selecciona `api-polizas`.
3. Haz clic en **Actions** → **Delete API**.
4. Escribe el nombre de la API para confirmar y haz clic en **Delete**.

### Paso 7.4 — Eliminar la Función Lambda

1. Ve al servicio **Lambda**.
2. Selecciona `funcion-poliza`.
3. Haz clic en **Actions** → **Delete**.
4. Confirma escribiendo `delete` y haz clic en **Delete**.

> ✅ **Checkpoint final:** Todos los recursos han sido eliminados.

