# Bot de finanzas

Bot de Telegram para anotar y consultar movimientos en Organizador_Financiero, el Google Sheet de finanzas personales de Jesús. El plan completo está en `docs/plan-tecnico.md`; léelo antes de proponer arquitectura. El libro por dentro está en `docs/organizador.md`; léelo antes de tocar cualquier celda.

## Estado

- 27/12/2026: plan redactado, sin código. Sigue la fase 0 (preparar).
- Actualiza esta sección al cerrar cada tarea o fase.

## Qué se hace aquí y qué no

- Aquí: el código del bot y todo lo que se construye en el organizador: diseño, colores, fórmulas, hojas, gráficas, funciones nuevas y la hoja Conexión.
- En el chat de finanzas de claude.ai: decisiones de dinero, revisión del mes, movimientos anotados y montos del presupuesto. No los cambies desde aquí.
- Las dos partes no se ven entre sí. Lo que una necesita de la otra pasa por la nota de traspaso (abajo).

## Stack

TypeScript estricto, grammY, Cloudflare Workers, D1, Google Sheets API con cuenta de servicio, Claude Haiku 5.5, Zod, Vitest y Wrangler.

## Herramientas

- Libro: conectores de Google Sheets y Google Drive de claude.ai. Compruébalos con `/mcp` al empezar. Si no aparecen, dilo y para; no los reemplaces con clics en el navegador.
- Vista: Claude en Chrome, solo para mirar cómo quedó y medir si el libro se congela. Los cambios van por la API.

## Reglas

1. En el organizador, el bot solo escribe Registro, columnas A a G. H, I y J son fórmulas.
2. El bot nunca modifica Presupuesto. Ahí solo avisa.
3. Nada se anota sin que Jesús toque Guardar.
4. En desarrollo, `SHEET_ID` apunta a una copia de pruebas. El libro real solo se usa en producción.
5. Antes de crear, copiar o borrar un archivo en Drive, pregunta. En Drive queda un solo organizador; la copia de pruebas se borra al cerrar la fase 2.
6. Antes de cambiar la estructura del libro real: explica el cambio, espera el sí, pruébalo en la copia y compara saldos y deudas antes y después. Los movimientos quedan intactos.
7. Pregunta antes de desplegar a producción, gastar dinero o cambiar permisos.
8. Token del bot, llave de Google, llave de Claude, `SHEET_ID` e ID de Telegram van en `wrangler secret` y, en local, en `.dev.vars` (en `.gitignore`).
9. Ni montos ni textos de movimientos en los logs. Las frases de prueba llevan montos inventados.

## Contrato con el organizador

- Resumen: `Conexión!A4:B30`, pares clave y valor. Busca por clave, no por fila. Una clave no se renombra ni se borra; se agregan nuevas.
- Listas válidas: `Motor!AM3:AM` (categorías) y `Motor!AN3:AN` (cuentas y cajitas).
- Movimientos: desde `Registro!A4`. Primera fila vacía: clave `registro_fila_libre`.
- Columnas A a G: fecha, movimiento, categoría, sale de, entra a, detalle, monto.
- Gasto: sin «entra a». Ingreso: sin «sale de». Transferencia: sin categoría.
- Escribe con `values.update` y `valueInputOption=RAW`. Fecha como número de serie (26/12/2026 = 46382); monto entero positivo.
- El salario que llega el último día del mes lleva fecha del 1 siguiente.
- La cuota y los abonos de la moto salen de Cajita Moto.
- El pago de la PS5 son dos filas desde Cajita Ps5: «Cuota PS5» y «Cuota PS5 hermano».
- Si `salario_registrado` es `no`, `libre_hoy` no sirve como límite.
- Motor y Conexión están ocultas. Zona horaria: America/Bogota.
- Libro en es_CO: las fórmulas separan argumentos con `;` y columnas de matriz con `\`. Decimal con coma.
- Las celdas crema son las que Jesús llena a mano. No pongas fórmulas ahí.

## Forma de trabajar

- Responde en español, con cifras exactas y sin adornos. Jesús es desarrollador: explica el porqué de una decisión, no lo básico.
- Una tarea del plan por rama. Prueba primero las reglas de montos, fechas y validación.
- Si el plan y el código se contradicen, dilo y corrige `docs/plan-tecnico.md`.

## Nota de traspaso

Cuando un cambio afecte el uso del organizador, termina con un bloque corto para pegar en el chat de finanzas: fecha, qué cambió, en qué hoja, qué debe hacer distinto Jesús y qué falta por probar.
