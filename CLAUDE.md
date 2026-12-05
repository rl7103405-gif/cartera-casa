# Mi Cartera — plantilla

PWA de finanzas personales para **una sola persona**, pensada para clonarse: cada usuario
tiene su propia copia del código y su propio proyecto de Firebase. Sin datos de nadie
precargados.

## Stack

- **HTML/CSS/JS puro en un solo `index.html`.** Sin frameworks, sin build, sin npm.
- **Firebase Firestore** (sincronización) y **Firebase Authentication** (email/password).
- Se publica tal cual en GitHub Pages.
- Archivos: `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`,
  `firestore.rules` (el ÚNICO ruleset del proyecto `mi-cartera-b43e0`, para las cinco carteras; se despliega solo desde aquí).

## Antes de usarla: 3 cosas que hay que personalizar

1. `index.html` → `firebaseConfig`: los 6 valores del proyecto de Firebase propio.
2. `index.html` → `ALLOWED_EMAIL`: el correo que puede entrar.
3. `firestore.rules` → Cada cuenta se identifica por su uid Y su correo (`soy(uid, correo)` en `cartera-casa\firestore.rules`, y los mismos pares en `PERMITIDOS` de `funciones\functions\index.js`). Una cuenta nueva o recreada: su uid sale de Authentication en la consola y se agrega en los DOS archivos antes de que entre; si no, queda fuera. Las pruebas de emulador usan una copia sin la línea del uid (`pruebas-sin-senal\reglas-emulador.mjs`) y `reglas-uid.mjs` prueba el archivo real (17-nov-2026, auditoría H1).

Ver `README.md` para el paso a paso completo.

## Qué trae

- **Inicio**: patrimonio total, tarjetas por cuenta, "cómo vas este mes", actualizar saldos,
  transferencias, tarjetas de crédito, registro de compras de acciones, temas de color.
- **Movimientos**: alta de gastos/ingresos e historial filtrable por tipo y periodo.
- **Metas**: metas de fin de año, proyección "camino a diciembre" y apartados de ahorro.
- **Perfil**: foto, datos personales, estándar financiero personalizado y calificación de hábitos.
- **Noticias**: titulares de tus acciones y de bancos vía RSS público.
- **Deudas**: quién te debe y a quién le debes, con historial por persona.
- **Resumen**: cierre del mes/año con coach, utilidades ("cuánto ganó tu dinero"), pasteles
  interactivos, categorías y gráficas de evolución.

## Conceptos centrales del código

- `calcCompoundAt(base, fechaStr, tasaPct, ms)`: interés compuesto diario (tasa nominal /365,
  días calendario completos). **Toda** cuenta que genere rendimiento pasa por aquí; nunca
  hardcodear un monto fijo por día.
- `parseFechaLocal()` / `hoyLocal()` / `msFechaMov()`: manejo de fechas en horario local para
  evitar el clásico bug de que `YYYY-MM-DD` se lea como UTC y muestre el día anterior.
- **Patrón de escritura**: mutación optimista + `writeBatch`/`runTransaction` + rollback en
  `catch` con `backupCuentas()`/`restoreCuentas()`. Si agregas un campo nuevo al estado que
  se mute en un flujo, agrégalo también al respaldo.
- `calcularCierre()` es un **modelo puro** (no toca el DOM); `textoCoach()`/`textoAnalisis()`
  generan texto; `cierreMesHTML()` pinta. No mezclar esas capas.
- `ESTANDARES` + `estandarDe(perfil)`: única fuente de umbrales financieros (ahorro objetivo,
  gasto máximo, meses de emergencia). Coach, cierre, racha y score los consumen; no
  hardcodear porcentajes sueltos.
- **Cuentas**: hoy están fijas en el código (`CUENTAS`, campos del `state`). Volverlas
  configurables por usuario es el siguiente paso planeado de esta plantilla.

## Sin señal (16/10/2026, traído de mi-cartera)

- Igual que en `mi-cartera` (su CLAUDE.md, sección "Sin señal"): la carga desde caché nunca se marca confirmada (banda arriba en `.bandas-conexion`, punto rojo, reintento solo con espera creciente); **gasto e ingreso** sin señal van a una bandeja propia del teléfono (`cartera-bandeja-<carpeta del sitio>`) y suben por `txDinero` con `requerirAusentes`; lo demás pide señal y avisa al instante (también "actualizar saldos", que aquí no pasa por `txDinero`).
- **Regla que no se rompe:** `altaGasto`/`altaIngreso` llevan `requerirAusentes:[ref]` desde el primer intento (sin eso, una respuesta perdida cobraba dos veces; reproducido aquí el 16-oct: 1000 -> 980 por un gasto de 10). Con `idFijo` (suscripciones) el `'ya-existe'` sigue siendo "ya lo registró alguien más este mes".
- **Lo propio de la casa:** `requiereQuien()` se exige AL CAPTURAR; el comando guarda `registradoPor` (y `dePapa` en ingresos) y sube tal cual, aunque después se elija a otro hermano en ese teléfono. `planAltaGasto`/`planAltaIngreso` usan `CAMPO_CUENTA` (deltas por campo de `casa/saldos`) y `tarjetaDelta` para el crédito BBVA; el documento que sube trae exactamente los mismos campos que un alta en línea.
- La lista de `desdeCache` en `loadFromFirebase` nombra EXACTAMENTE las 13 lecturas de esta copia (`sDoc, pDoc, perDoc, tDoc, hDoc, aDoc, cDoc, gSnap, iSnap, trSnap, mDoc, mkDoc, cxDoc`; las dos últimas desde el 20-oct: `casa/mercado` con el tipo de cambio y `casa/cuentasX`): una variable que no existe tumba la carga.
- Pruebas con emuladores (nunca producción): `Desktop\CARTERA\pruebas-sin-senal\` (`adaptar-pruebas.mjs`); la casa además necesita elegir quién antes de registrar y sembrar `casa/saldos` solo con `efectivo` y `nuSaldo`.

## Reglas de trabajo

1. **Un solo commit por tanda de cambios** — GitHub Pages atasca su cola de deploys si se
   suben varios commits seguidos.
2. Si cambias `sw.js`, **sube también la versión de `CACHE`** para invalidar el caché viejo.
3. `ALLOWED_EMAIL` es solo un gate de UI: la seguridad real está en `firestore.rules` (uid y correo de cada cuenta).
4. Validar siempre lo que viene de Firestore (`Number.isFinite`, arrays, regex) — un dato
   corrupto no debe romper la app ni propagar `NaN` a los saldos.
5. Escapar con `escapeHtml()` cualquier texto del usuario que se interpole en HTML.

## Aportación de papá (cartera de la casa, 30/09/2026)

- **El monto se edita en Perfil** (sección "aportación de papá", `guardarAporte`, sin `prompt()`).
  Guarda historial en `casa/metas`:
  - `aportes = [{desde:'AAAA-MM', monto}]`: la cuota de un mes es la última entrada con
    `desde <= mes`. No se aceptan meses futuros.
  - `aporteInicio`: el primer mes que se cuenta. Se corrige con `cambiarInicioAporte`.
  - `aporteMensual`: espejo del monto vigente para versiones viejas. Si no coincide, Inicio avisa
    y manda el historial.
- **El arrastre se CALCULA; nunca se escribe.** Lo que papá da de más o de menos en un mes cerrado
  pasa al siguiente. Lo hace `cuentaPapa()`, en centavos, con TODOS los ingresos válidos del mes,
  porque hoy papá es la única fuente de dinero de la casa. Si se edita o borra un ingreso, se
  corrige solo, y tres teléfonos no pueden duplicarlo.
- **Deudas:** tarjeta derivada de solo lectura (`renderPapaDeuda`, en `#papa-deuda`): su monto y una liga a la
  pestaña papá. **No entra al balance total.**
- **Limitación aceptada:** los ingresos no se sincronizan en vivo entre teléfonos (límite de
  lecturas). La pestaña papá los relee al abrirla (máximo una vez por minuto) y con su botón "actualizar".
- **Solo cuenta el dinero de papá = categoría «Mes papá»** (`CAT_PAPA`, `catPapa`). Es la ÚNICA categoría
  de ingreso por omisión. `esDePapa`: la categoría es «Mes papá», o `dePapa===true`, o el ingreso no
  trae el campo (los anteriores al 30/09 cuentan como antes). El alta guarda `dePapa=catPapa(cat)`. El
  lápiz solo manda los campos que cambiaron, y si cambia la categoría recalcula `dePapa`.
- **Migración única de categorías de ingreso** (`migrarCatsIngreso`): la bandera `catsIngresoV2` vive
  en `casa/metas`, NO en `categorias`, porque las versiones viejas reescriben `categorias` completo.
- **Agregar categoría:** modal propio (`cat-back`, `guardarCatNueva`), sin `prompt()`, que devuelve null
  en la PWA instalada. Suma con `arrayUnion`; ya no se reescribe la lista (`saveCategorias` se quitó).
  **Todavía usan `prompt()`:** perfil de la casa, meta y apartados. Tienen el mismo riesgo.
- **Movimientos, "quién registró los gastos":** sale por persona del periodo, con filtro que se
  conserva al cambiar de periodo. Las claves salen de `QUIENES`, nunca del dato. Clases `.qr-*`:
  `.quien-bar` ya existía y chocaban.
- **Pruebas:** `node test-papa.mjs`, 23 casos contra las funciones reales del `index.html`.

## Pestaña papá (3-nov-2026, publicada)

- **Solo lectura.** Segunda en la barra (`#page-papa`, `renderPestanaPapa`). No guarda nada nuevo ni mueve un peso: sale de `casa/metas` y de los ingresos de papá. Sin `setDoc`, `runTransaction` ni `txDinero`; el botón de depósito lleva a la forma de ingresos de siempre. La segunda tanda del plan (notas y ajustes por mes) no está hecha. Plan: `Desktop\CARTERA\documentos\plan-de-codeo\plan-casa-pestana-papa-2026-11-02.md`.
- **`libroPapa()` y `depositosPapa()`** viven junto a `cuentaPapa`, dentro del tramo que extraen las pruebas (entre `const RE_MES=` y `const txtDepositos=`). `cuentaPapa` no se toca. Reglas: el dinero cubre primero el mes más viejo sin cubrir, cada depósito conserva su fecha, y el total es el mismo de `cuentaPapa`/`estadoPapa`: `debe` = atraso, `aFavor` = `deMas`, `debe + mes.falta` = `pendiente`. Lo de antes del mes de inicio o con fecha de un mes futuro no entra. El mes en curso nunca cuenta como deuda.
- **"Actualizar" (`releerIngresosPapa`) nunca pisa una operación de dinero:** con `dineroOcupado` se encola en `snapsPendientes` para volver a leer al soltar (no se guarda lo leído: sería de antes de la operación), y si `genDinero` cambió mientras leía, tira lo leído y repite. Con la copia local no aparenta estar al día. **No llama a `render()`**, que puede guardar la foto del día: repinta con `repintarTrasIngresos`.
- **"Actualizar" relee solo los ingresos**, así que el resumen puede quedar con ingresos frescos y gastos viejos hasta recargar la app. Aceptado así; no se cambia. La lectura tiene plazo de 15 s (si vence, no toca nada y la lectura tardía se tira); con la carga de la copia local y señal, "actualizar" reintenta la carga completa (`window.reintentarSync()`).
- **Sin cifra de la familia en el código:** `APORTE_MENSUAL_DEFAULT` es `null`. El monto que se enseña sale de `montoVigente()` (cuota vigente del historial; si no hay historial, `aporteMensual`; si no hay nada, `null`). Sin ninguno de los dos, Inicio dice "no hay un monto acordado" y Perfil deja el campo vacío.
- **"Cuánto debe" no es dinero que ya se tiene:** no entra a `total-display`, patrimonio neto, balance de deudas, foto diaria ni exportaciones.
- **Sin señal:** con la carga completa desde la copia dice "sin confirmar". Si la copia no alcanzó (`datosCargados` falso: `pintarDesdeCache` no trae `casa/metas`) dice que falta señal, sin cifras. Lo que espera en la bandeja no cuenta; `depositosEnBandeja` dice cuántos.
- **Modo privado:** montos por `fmt`/`fmtMov`, ninguno en `title` ni `aria-label`, y las notas no se enseñan porque pueden traer cifras. La barra del mes sí deja ver la proporción, igual que en Inicio.
- **Depósito recién confirmado (3-nov, ciclo 1):** una lectura lanzada justo después de soltar el candado puede volver sin él y `genDinero`/`dineroOcupado` no la detienen. `ingresosRecientes` (id -> hora y el mismo objeto de `state.ingresos`) recuerda 2 min lo que ESTA sesión confirmó (`altaIngreso`, `altaMovX`, bandeja); `releerIngresosPapa` lo conserva (`ingresosConRecientes`), no marca `ingresosLeidosEn` y pone `ingresosPorRelear` para que abrir la pestaña relea. Borrar con la app o descubrir que ya no existe lo olvida; pasada la ventana manda el servidor. No hay escrituras nuevas. `loadFromFirebase` y `pintarDesdeCache` NO tienen esta defensa (pendiente).
- **Pruebas:** `node test-libro-papa.mjs` (57 unitarias y 3000 escenarios al azar contra `cuentaPapa` y `estadoPapa`); punta a punta en `Desktop\CARTERA\pruebas-sin-senal\casa\papa\` (ver su `LEEME`).

## Deudas con tarjeta (16/10/2026)

Igual que en `mi-cartera` (su CLAUDE.md, sección "Deudas con tarjeta"): las tarjetas de crédito de esta copia sirven para "me deben"/"le pagué" (suben su deuda) y se apagan cuando el dinero entra; `txDinero` trata un movimiento con id ya aplicado como `ya-existe` (éxito, sin cobrar dos veces) y `yaAplicado()` repinta Deudas. Pruebas: `deudas-tarjeta.mjs` y `deudas-doble.mjs` en `Desktop\CARTERA\pruebas-sin-senal\`.

## Cuentas en otra moneda (20/10/2026, traído de mi-cartera; revisado por code-reviewer, pentester y qa-tester)

- Cuentas en AUD/USD/EUR/CNY que la persona agrega en Perfil, en `<NS>/cuentasX` (aparte de saldos). Un gasto o ingreso en otra moneda guarda `monto` YA EN PESOS al tipo del día + `montoOrig/moneda/tc/tcFecha`; los totales de siempre no cambian. Una cuenta `x_` nunca va en `plan.deltas`: va en `plan.fx`; la reversa al borrar sale del documento del servidor (`reversaX`). Tipo de cambio de Frankfurter una vez al día, solo si hay cuentas en otra moneda, en `<NS>/mercado.fx`. Las reglas (`cartera-casa/firestore.rules`) exigen que crear o borrar un movimiento `x_` mueva el saldo de esa cuenta en la misma operación: **desplegarlas antes de publicar**.
- Detalle completo, reglas que no se rompen y pruebas: `mi-cartera/CLAUDE.md`, sección "Cuentas en otra moneda".
- Propio de esta copia: altas, transferencias, saldo y alta de cuenta piden quién captura (`registradoPor`); `guardarSaldoX` y `agregarCuentaX` dejan rastro en `casa_ajustes` con el saldo LEÍDO DEL SERVIDOR (`plan.fx.auditoria`). Como no hay `movBorrar`, txDinero lee cada doc de `plan.borrar` para la reversa. `casa/mercado` es nuevo y queda fuera del todo o nada de la copia local. Los ingresos `x_` de papá cuentan en `cuentaPapa` (su `monto` ya está en pesos). Prueba propia: `pruebas-sin-senal/casa/test-monedas-casa.mjs`.

## Desde el 5-dic-2026: la casa corre la base de Mi Cartera

`index.html` ya NO se edita aquí: lo escribe `Desktop\CARTERA\copias\armar.mjs casa` desde `mi-cartera\index.html` con `CFG.casa`
(quién registra con Roberto, Elita, Natalia y Mamá; la cuenta de papá; metas con merge). Un cambio en la base llega a la casa volviendo a
correr `armar.mjs casa`. Detalle completo en `mi-cartera\CLAUDE.local.md`, sección "Fundview Casa corre la base". Las reglas siguen viviendo y
desplegándose solo desde aquí; la base lee `casa_rendimientos`, así que **las reglas van ANTES que la app**. Pruebas:
`pruebas-sin-senal\casa\papa\e2e-casa-base.mjs` y `e2e-papa.mjs` contra la casa armada.
