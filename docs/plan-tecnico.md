# Plan técnico del bot de finanzas

26 de diciembre de 2026. Copia de trabajo para el repositorio: desde aquí manda esta versión.

## Resumen

El bot empieza en Telegram, corre en Cloudflare Workers y usa Organizador_Financiero (Google Sheets; su ID va en `SHEET_ID`) como única fuente de datos. Anota un movimiento solo después de una confirmación y nunca modifica el Presupuesto: ahí solo avisa.

| Tema | Elección | Razón |
| --- | --- | --- |
| Canal | Telegram; WhatsApp queda preparado para después | Sin costo por mensaje ni número aparte |
| Servidor | Cloudflare Workers con TypeScript y grammY | El plan gratis sobra para una persona |
| Datos | El Google Sheets actual, por su API | Las fórmulas ya calculan todo; no se duplican |
| Estado del bot | Cloudflare D1 (SQLite) | Evita duplicados y permite deshacer |
| Lenguaje natural | Reglas propias primero, Claude Haiku 5.5 después | Lo común sale gratis; lo raro cuesta centavos |
| Costo mensual | Menos de $1.000 | Detalle en Stack y costos |

## Telegram o WhatsApp

Telegram gana para la primera versión: se crea en minutos, no cobra por mensaje y el bot puede escribir primero. En WhatsApp los avisos diarios necesitan plantillas aprobadas y se cobran.

| Criterio | Telegram | WhatsApp (Cloud API) |
| --- | --- | --- |
| Alta | Un bot con [BotFather](https://core.telegram.org/bots/features#botfather) | App de Meta y un [número propio que no esté en uso en WhatsApp](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-phone-numbers/phone-numbers/) |
| Responder a un mensaje | Sin costo | [1.000 respuestas gratis al mes](https://www.swarmhit.com/blog/whatsapp-business-api-pricing); después US$0,0020 cada una desde enero de 2027 |
| Avisar sin que escriban antes | Permitido y sin costo | Fuera de la ventana de 24 horas, plantilla aprobada a US$0,0020 |
| Regla sobre IA | Admite bots con IA | [Prohíbe asistentes de IA generales](https://spidev.ai/en/blog/ai-agents-on-whatsapp-business-2026) como función principal |
| Pantalla propia dentro del chat | [Mini Apps](https://core.telegram.org/bots/webapps) | Flows: solo formularios |

Para no rehacer el trabajo, el código separa el canal del resto. El núcleo recibe un mensaje neutro (`usuario`, `texto`, `adjunto`, `botón`) y devuelve una respuesta neutra; WhatsApp entra después como otro adaptador.

## Arquitectura

Todo el bot es un solo Worker sin servidor que mantener. El organizador sigue siendo la fuente única: si el bot se cae, el libro funciona igual a mano.

```mermaid
flowchart LR
  TG[Telegram] <--> R
  WA["WhatsApp, después"] -.-> R
  subgraph W[Cloudflare Worker]
    R["Recibir: secreto, ID y repetidos"] --> I["Interpretar: reglas y Claude"]
    I --> C["Confirmar, escribir y releer"]
    A[Avisos por reloj]
  end
  R <--> D1[(Cloudflare D1)]
  I <--> CL["Claude Haiku 5.5: texto y listas, sin saldos"]
  C <--> GS[("Google Sheet: lee Conexión y Motor, escribe Registro A a G")]
  GS --> A
  A --> TG
```

Recorrido de «almuerzo 15 mil nequi»:

1. Telegram entrega el mensaje al Worker, que comprueba el secreto, el ID del usuario y que el mensaje no se haya procesado ya.
2. Las reglas reconocen el monto ($15.000) y la cuenta (Nequi). La categoría sale de las palabras clave; si faltara algo, se le pregunta a Claude.
3. El bot responde con una tarjeta: Gasto · Disfrute · Nequi · $15.000 · hoy, con los botones Guardar, Cambiar y Cancelar.
4. Al tocar Guardar, escribe la fila en Registro, la vuelve a leer y contesta con lo que queda libre hoy.

## Stack y costos

Lo único que se paga es Claude: unos $580 al mes con 600 mensajes interpretados, a $3.500 por dólar. Hoy se anotan cerca de 50 movimientos al mes, así que el gasto real sería menor.

| Pieza | Tecnología | Plan gratis o precio |
| --- | --- | --- |
| Canal | [Telegram Bot API](https://core.telegram.org/bots/api) | Sin costo; archivos de hasta 20 MB |
| Bot | TypeScript con [grammY](https://grammy.dev/hosting/cloudflare-workers-nodejs) | Código abierto |
| Servidor y reloj | [Cloudflare Workers](https://developers.cloudflare.com/workers/platform/limits/) | 100.000 solicitudes al día, 10 ms de CPU por solicitud y 5 tareas programadas |
| Estado del bot | [Cloudflare D1](https://developers.cloudflare.com/d1/platform/pricing/) | 5 millones de filas leídas y 100.000 escritas al día |
| Organizador | [Google Sheets API](https://developers.google.com/workspace/sheets/api/limits) con cuenta de servicio | Sin costo; 60 lecturas y 60 escrituras por minuto |
| Lenguaje natural y fotos | [Claude Haiku 5.5](https://platform.claude.com/docs/en/about-claude/pricing) con [salida estructurada](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) | US$0,10 por millón de tokens de entrada y US$0,50 de salida |
| Notas de voz | [Whisper en Workers AI](https://developers.cloudflare.com/workers-ai/platform/pricing/) | 10.000 neuronas al día, unos 214 minutos de audio |
| Pruebas y despliegue | Vitest, Wrangler y GitHub Actions | Sin costo a este tamaño |

El cálculo de Claude supone 2.000 tokens de entrada y 150 de salida por mensaje. El límite que hay que vigilar es el de 10 ms de CPU; la espera de red no cuenta, y el plan pago cuesta US$5 al mes si algún día hace falta.

Apps Script quedó descartado aunque vive dentro del mismo Sheet: [los datos que recibe `doPost`](https://developers.google.com/apps-script/guides/web) no traen los encabezados, y sin ellos no se puede comprobar el secreto que envía Telegram.

## Datos: cómo lee y escribe

El organizador ya trae la base: la hoja oculta Conexión publica 27 claves con nombre fijo y define cómo se llena Registro. El bot solo escribe las columnas A a G de Registro; H, I y J son fórmulas.

| Lee | Rango | Contenido |
| --- | --- | --- |
| Resumen | `Conexión!A4:B30` | Libre hoy, Disfrute, saldos, moto, próximo pago, avisos y fila libre |
| Listas válidas | `Motor!AM3:AN` | 20 categorías y 11 cuentas y cajitas |
| Movimientos | `Registro!A4:J` | Historial, tipo y grupo de Disfrute |

Cada movimiento cumple una de estas tres formas; cualquier otra se rechaza antes de mostrar la tarjeta.

| Movimiento | Categoría | Sale de | Entra a |
| --- | --- | --- | --- |
| Gasto | De la lista | De la lista | Vacía |
| Ingreso | De la lista | Vacía | De la lista |
| Transferencia | Vacía | De la lista | De la lista |

### Pasos de una escritura

1. Leer `registro_fila_libre` y comprobar que A a G de esa fila estén vacías.
2. Marcar la operación como `escribiendo` en D1, con su fila.
3. Escribir con `values.update` en modo `RAW`: la fecha como número de serie (26/12/2026 es 46382) y el monto como entero positivo.
4. Releer la fila con la columna H. Si «Revisar» trae texto, mostrarlo en el chat.
5. Marcar `escrita` y responder con el nuevo `libre_hoy`.

Si la escritura se corta, el siguiente intento relee la fila antes de repetir. Así no se duplica un gasto.

### Reglas propias del libro

- El salario que llega el último día del mes se anota con fecha del 1 siguiente.
- La cuota de la moto y sus abonos salen de Cajita Moto.
- El pago de la PS5 son dos filas desde Cajita Ps5: «Cuota PS5» y «Cuota PS5 hermano».
- Si `salario_registrado` es `no`, `libre_hoy` no sirve como límite y el bot lo dice.
- Deshacer borra A a G solo si la fila sigue igual a como la escribió el bot.

### Tablas en D1

```sql
CREATE TABLE updates (update_id INTEGER PRIMARY KEY, recibido_en TEXT NOT NULL);

CREATE TABLE operaciones (
  id TEXT PRIMARY KEY,
  chat_id INTEGER NOT NULL,
  texto TEXT,
  datos TEXT NOT NULL,
  estado TEXT NOT NULL CHECK (estado IN
    ('pendiente','escribiendo','escrita','cancelada','deshecha','error')),
  fila INTEGER,
  creada_en TEXT NOT NULL,
  actualizada_en TEXT NOT NULL
);

CREATE TABLE avisos_enviados (clave TEXT PRIMARY KEY, enviado_en TEXT NOT NULL);

CREATE TABLE ajustes (clave TEXT PRIMARY KEY, valor TEXT NOT NULL);
```

`datos` guarda en JSON las siete columnas del movimiento. `avisos_enviados` usa claves como `cuota_moto:2027-02-01` para no repetir un aviso.

## Funciones del bot

El bot hace tres cosas: anotar, consultar y avisar. Si el mensaje no dice la cuenta, propone Bancolombia, de donde salieron 88 de los 100 gastos anotados desde octubre.

### Anotar

| Mensaje | Lo que propone en la tarjeta |
| --- | --- |
| «almuerzo 15 mil nequi» | Gasto · Disfrute · sale de Nequi · $15.000 |
| «me llegó el salario, 2.000.000» | Ingreso · Salario · entra a Bancolombia, y después el reparto del mes |
| «pasé 400.000 a la cajita moto» | Transferencia · de Bancolombia a Cajita Moto |
| «pagué la cuota de la moto» | Gasto · Cuota Moto · sale de Cajita Moto, con el valor de `moto_proxima_cuota` |
| «pagué la PS5» | Dos gastos desde Cajita Ps5, una mitad cada uno |
| «borra lo último» | Deshacer la última fila que escribió el bot |

### Consultar

| Comando | Ejemplo hablado | Fuente |
| --- | --- | --- |
| `/hoy` | «¿cuánto puedo gastar?» | `libre_hoy`, `disfrute_queda`, `disfrute_por_dia` |
| `/saldos` | «¿cuánto tengo en Nequi?» | Claves `saldo_…` |
| `/moto` | «¿cuánto debo de la moto?» | Claves `moto_…` |
| `/pagos` | «¿qué sigue por pagar?» | `proximo_pago` y `por_pagar_mes` |
| `/mes` | «¿cuánto llevo en comida?» | Suma de Registro por categoría o grupo |

### Avisar

- Tres días antes de un pago y el mismo día, si no está anotado.
- Cuando `dias_sin_anotar` llega a 2.
- Cuando Disfrute pasa del plan del mes.
- El día 1, el cierre del mes anterior.

Sale como máximo un aviso por tema al día. Ninguno cambia el Presupuesto: muestra la cifra y el enlace a la hoja.

## Seguridad y privacidad

Lo primero es cerrar el acceso del organizador: hoy cualquiera que tenga el enlace puede editarlo. Tiene que quedar en Restringido y compartido como Editor solo con la cuenta de servicio del bot.

- **Un solo usuario:** el bot compara el ID de Telegram con el permitido e ignora a los demás.
- **Mensajes auténticos:** el Worker exige el encabezado [`X-Telegram-Bot-Api-Secret-Token`](https://core.telegram.org/bots/api#setwebhook) y rechaza lo que no lo traiga.
- **Claves:** el token del bot, la llave de Google y la de Claude van en `wrangler secret`. En local, en `.dev.vars`, fuera del repositorio.
- **Permiso mínimo:** la cuenta de servicio solo ve este archivo, porque solo este se comparte con ella.
- **Claude:** recibe el texto del mensaje y las listas de categorías y cuentas. Nunca recibe los saldos.
- **Texto malicioso:** el modo `RAW` guarda como texto un detalle que empiece por `=`, sin ejecutarlo.
- **Registros técnicos:** los logs llevan el ID de la operación y el error, nunca montos ni textos.
- **Telegram:** los chats con bots no van cifrados de extremo a extremo. No se envían contraseñas ni números de tarjeta.
- **Banco:** el bot no se conecta a Bancolombia ni mueve dinero. Solo anota.

### Si algo falla

| Falla | Respuesta del bot |
| --- | --- |
| Telegram repite un mensaje | Se descarta por `update_id` |
| Llegan dos mensajes juntos | Se procesan de a uno, con `max_connections` en 1 |
| Google no responde | La operación queda pendiente y el chat dice que no se guardó |
| Claude no responde | Siguen las reglas propias y los botones para elegir a mano |
| El Worker se cae | Telegram guarda los mensajes hasta 24 horas |

Una vez por semana, una tarea copia Registro a D1. Así hay respaldo sin crear otro archivo en Drive.

## Fases

Primero se lee y después se escribe: la fase 1 prueba todas las conexiones sin tocar un solo dato. La versión útil termina en la fase 2.

| Fase | Entrega | Se pasa a la siguiente cuando |
| --- | --- | --- |
| 0. Preparar | Cuentas, repositorio y acceso del bot al organizador | El bot contesta `/ping` solo a mi ID |
| 1. Consultar | Solo lectura: `/hoy`, `/saldos`, `/moto`, `/pagos` y `/mes` | Las cifras coinciden con el Tablero siete días seguidos |
| 2. Anotar | Lenguaje natural, tarjeta de confirmación y deshacer | Hay 50 movimientos seguidos sin corregir nada a mano |
| 3. Avisar | Pagos que vienen, Disfrute, días sin anotar y cierre de mes | Pasan dos semanas sin avisos repetidos ni falsos |
| 4. Ampliar | Notas de voz, foto del comprobante y preguntas libres | El uso diario justifica una app propia |
| 5. App o WhatsApp | Mini App, base de datos propia u otro canal | |

### Fase 1: consultar

- [ ] Obtener el token de Google: firmar el JWT con WebCrypto y guardarlo en D1 mientras dure
- [ ] Leer Conexión y validar sus claves con Zod
- [ ] Agregar a Conexión el saldo de cada cajita y una clave `version`
- [ ] Programar `/hoy`, `/saldos`, `/moto`, `/pagos` y `/mes`
- [ ] Medir la CPU de cada comando frente al límite de 10 ms

### Fase 2: anotar

- [ ] Reglas para montos («15 mil», «15k», «1,2 millones») y fechas («ayer», «el 5»)
- [ ] `frases.json`: frases reales del Registro, con los montos cambiados, y el movimiento esperado
- [ ] Esquema de Claude con las categorías y cuentas como lista cerrada, comparadas [sin distinguir mayúsculas](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/earlier-models)
- [ ] Tarjeta con Guardar, Cambiar y Cancelar
- [ ] Escritura en cinco pasos y deshacer
- [ ] Prueba de corte: apagar la red a mitad de una escritura y confirmar que no se duplica

### Estructura del repositorio

```text
bot-finanzas/
  src/
    index.ts                 webhook y tareas programadas
    canales/telegram.ts      convierte a mensaje neutro
    nucleo/interpretar.ts    reglas y, si no alcanzan, Claude
    nucleo/validar.ts        las tres formas de movimiento
    nucleo/operaciones.ts    tarjeta, guardar y deshacer
    nucleo/avisos.ts         qué avisar y cuándo
    datos/sheets.ts          token, lectura y escritura
    datos/d1.ts              estado del bot
    ia/claude.ts             esquema y llamada
  migraciones/0001_inicial.sql
  pruebas/frases.json
  wrangler.toml
```

## Preparación y decisiones pendientes

### Fase 0: preparar

- [ ] Cambiar el acceso del organizador a Restringido
- [ ] Crear el bot con [BotFather](https://t.me/BotFather) y guardar el token
- [ ] Crear la cuenta de [Cloudflare](https://dash.cloudflare.com/sign-up)
- [ ] Crear un proyecto en [Google Cloud](https://console.cloud.google.com/), activar Sheets API y crear la [cuenta de servicio](https://developers.google.com/workspace/guides/create-credentials)
- [ ] Compartir el organizador como Editor con el correo de esa cuenta
- [ ] Abrir [Claude Console](https://platform.claude.com/) y poner un tope de gasto mensual
- [ ] Crear el repositorio privado en GitHub
- [ ] Iniciar el proyecto con `npm create cloudflare@latest` e instalar `grammy`
- [ ] Publicar `/ping` y registrar el webhook con `secret_token`, `max_connections` en 1 y solo `message` y `callback_query`

### Decisiones

| Decisión | Propuesta | Otra opción |
| --- | --- | --- |
| Lenguaje | TypeScript: es lo natural en Workers | Python con FastAPI y aiogram, en otro servidor |
| Libro de pruebas | Una copia temporal en Drive durante las fases 1 y 2, que se borra al cerrar | Probar en el libro real y deshacer cada prueba |
| Aviso diario | 8:00 p. m. | Otra hora, o solo cuando haya algo que decir |
| Preguntas libres (fase 4) | Enviar a Claude solo totales por categoría | Enviar también los movimientos con su detalle |

Falta un dato para ponerles fecha a las fases: cuántas horas por semana se le pueden dedicar.
