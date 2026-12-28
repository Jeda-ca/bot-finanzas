# Mapa técnico de Organizador_Financiero

Cómo está hecho el Google Sheet, para cambiarlo sin dañarlo. Levantado leyendo las fórmulas del libro el 27/12/2026. Si algo no coincide con el libro, manda el libro: corrige este archivo.

No trae montos. Tampoco el ID del libro, que va en `SHEET_ID`.

## Hojas

| Hoja | sheetId | Para qué | Quién escribe |
| --- | --- | --- | --- |
| Tablero | 101 | Resumen del día y del mes, avisos, lo que viene | Solo el mes que se mira (`K2`) |
| Registro | 13 | Cada movimiento, uno por fila (4 a 1203) | Jesús o el bot, columnas A a G |
| Presupuesto | 102 | Plan por categoría, oct 2026 a dic 2028 | Jesús, en celdas crema |
| Estadísticas | 105 | Tendencias, resumen del año y palabras de cada grupo de Disfrute | Filtros `B4` y `K4`, año `B21`, palabras `K42:K46` |
| Cuentas | 103 | Cuentas (5 a 10), cajitas (16 a 24) y pagos que vienen (29 a 36) | Jesús, en celdas crema |
| Deudas | 104 | Deudas (5 a 10) y la mitad del hermano en la PS5 (14 a 20) | Jesús, en celdas crema |
| Moto | 20 | Amortización del crédito mes a mes (12 a 35) | Abonos (`C`), abono extra (`D`), saldo del banco (`I`) |
| Guía | 106 | Instrucciones, sin fórmulas | Se actualiza cuando cambia el uso |
| Motor | 107, oculta | Todos los cálculos intermedios | Nadie |
| Conexión | 108, oculta | Contrato con el bot: clave y valor | Nadie |

El cálculo va en un sentido: Registro y lo escrito en Presupuesto, Cuentas, Deudas y Moto alimentan Motor; Tablero, Estadísticas y Conexión solo muestran. Un cálculo nuevo va en Motor, no en Tablero.

## Rangos con nombre

- Registro desde la fila 1 (con encabezado): `reg_fecha`, `reg_mov`, `reg_cat`, `reg_sale`, `reg_entra`, `reg_monto`, `reg_tipo`, `reg_grupo`. Para `SUMIFS`.
- Registro desde la fila 4: `regf_fecha`, `regf_mov`, `regf_cat`, `regf_sale`, `regf_entra`, `regf_det`, `regf_monto`. Para `FILTER` y `SUMPRODUCT`.
- Presupuesto: `plan_cat` (A8:A48), `plan_tipo` (B8:B48), `plan_mat` (C8:AC48).
- Moto: `moto_mes`, `moto_cuota`, `moto_abono`, `moto_pagado` (filas 12 a 35).
- Motor: `fecha_hoy` (R3), `mes_actual` (R4), `mes_idx` (R5), `tolerancia` (R8, 1 %), `mes_ini` (A3:A29), `mes_txt` (C3:C29).
- Conexión: `conexion` (A4:B30).

No mezcles `reg_` con `regf_` en una misma fórmula: tienen distinto tamaño.

## Motor por bloques

| Columnas | Contenido |
| --- | --- |
| A a O | Una fila por mes (27): ingresos, gastos, hermano, cajitas, saldo al cierre, Disfrute neto, salario |
| Q, R | Datos del día; la etiqueta está en Q |
| T a AD | Plan y real por categoría (60 filas), del mes que se mira y del mes actual |
| AF a AI | Lo que viene: deudas (3 a 8) y pagos de Cuentas (9 a 16) |
| AK | Avisos. `●` es urgente y `○` es para tener en cuenta |
| AM, AN | Listas de los desplegables: categorías, y cuentas y cajitas |
| AP a BJ | Series de las gráficas y listas de Estadísticas |
| Filas 65 a 87 | Proyección del saldo de cada cajita, con sus pagos (80 a 87) |

Celdas que más se usan: `R17` libre hoy, `R13` lo que falta para la PS5, `R14` lo demás por pagar, `R16` salario que falta por entrar, `R20` lo que queda de Disfrute, `R22` cierre calculado del mes, `R27` fila libre del Registro, `R36` lo anotado con fecha del próximo mes.

## Cómo se comporta el dinero

1. Saldo de una cuenta o cajita = lo que entró (Ingreso y Transferencia) menos lo que salió (Gasto y Transferencia).
2. Libre hoy = cuentas − lo anotado con fecha del próximo mes − lo que falta para la PS5 − lo demás por pagar del mes.
3. Un Ingreso con categoría de gasto es una devolución y resta de esa categoría. No cuenta como ingreso.
4. La plata del hermano para la PS5 no es ingreso ni gasto propio. Usa «Aporte hermano PS5» y «Cuota PS5 hermano».
5. Pasar plata a una cajita es ahorro, no gasto. Se gasta cuando sale de la cajita.
6. «Compra de meta» se muestra aparte y no infla el gasto del mes.
7. En Presupuesto, cada mes copia el anterior hasta donde se escriba un monto. El sobrante o faltante pasa al mes siguiente.
8. Cajita Moto recibe la cuota del día 1 siguiente más el abono del mes. Por eso «Cuota Moto» va en $0 en Presupuesto: ponerla también ahí la contaría dos veces.
9. El banco calcula el interés de la moto por días, con año de 360. El abono se cuenta el día 6 y el extra el 21 (`Moto!D73`, `D78`, `D79`).
10. El organizador avisa y nunca ajusta solo el Presupuesto.

## Nombres de los que dependen fórmulas

No los cambies sin buscar primero en todo el libro: «Salario», «Cuota PS5», «Cuota PS5 hermano», «Aporte hermano PS5», «Cuota Moto», «Cajita Ps5», «Cajita Moto», «Cajita Emergencias», «Compra de meta», «Ajuste de cuadre» y los cuatro nombres de cuenta que lee Conexión (Bancolombia, Nequi, Efectivo, Nu). Tampoco los seis tipos de la columna B de Presupuesto: Ingreso, Gasto fijo, Deuda, Ahorro, Disfrute y Extraordinario. Toda cajita empieza por «Cajita ».

## Trampas conocidas

- Libro en es_CO: `;` entre argumentos, `\` entre columnas de una matriz, coma decimal. En formato condicional, los nombres de función van en español, excepto `ISFORMULA`.
- `Registro!H3:J3` y `Motor!AM3`, `AN3`, `BD3`, `BG3`, `BH3` se derraman hacia abajo. Escribir debajo los rompe.
- En Registro y Moto, un texto donde va un número puede dañar cientos de celdas. Por eso `Moto!W` usa `IFERROR` dentro de `SUMPRODUCT`.
- Las filas 25 a 30 de Presupuesto salen de Deudas, y las 32 a 40, de Cuentas. No se escriben a mano.
- Insertar o borrar filas en Presupuesto mueve referencias fijas (`$C$14`, `$C$24`, `$C$31`, `$C$41`, `$C$45`). Hay filas vacías en cada grupo: úsalas.
- El libro llegó a congelarse. Evita fórmulas de columna completa, `SUMPRODUCT` nuevos sobre todo el Registro y más formato condicional.
- La detección de pago en `Cuentas!F29:F36` no distingue dos pagos hechos el mismo mes desde la misma cajita. Hoy no ocurre. Hay que resolverlo antes de agregar tecnomecánica junto al SOAT.

## Diseño

- Fuente Manrope. Colores del tema: verde oscuro `#14382C` (ACCENT1), verde `#1E7A55` (ACCENT2), fondos `#F4F6F0` y `#DFE8DC` (ACCENT3 y 4), ámbar `#C67F14` (ACCENT5), crema `#FFF8E3` (ACCENT6), texto `#1C2A22`.
- Usa colores del tema, no hexadecimales, salvo en `SPARKLINE`, que no los acepta.
- Crema significa «lo lleno yo». Rojo, ámbar y verde son solo para estados.
- Son 5 gráficas: 2 en Tablero, 2 en Estadísticas y 1 en Moto. Jesús prefiere pocas y enfocadas.
- Textos cortos, en primera persona y sin tecnicismos.

## Cómo hacer un cambio

1. Lee las fórmulas de la zona y busca quién depende de ellas.
2. Explica a Jesús qué cambia y espera su sí.
3. Aplícalo en la copia de pruebas.
4. Simula ahí: un gasto, un ingreso, una transferencia, un cambio de mes y un dato mal escrito.
5. Pásalo al libro real.
6. Compara antes y después: número de movimientos, saldos, deuda total, patrimonio y libre hoy. Solo puede variar lo que el cambio buscaba.
7. Busca celdas con error en todas las hojas.
8. Mira en Chrome las hojas que cambiaste. La API no muestra textos cortados ni gráficas mal ubicadas.
9. Actualiza la hoja Guía, este mapa y la nota de traspaso.
