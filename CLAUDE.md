# JLP (jlpog.app) — pedidos, estado y plan

Este archivo es la memoria de trabajo del app de Pato. Léelo antes de tocar JLP, Tracker, Finanzas, el puente o Fede.

## Reglas de trabajo (siempre)

1. **Pedido nuevo → agente `pato-pedidos`.** Cada vez que Pato pida algo nuevo del app, llama primero al agente `pato-pedidos` con su mensaje (y capturas si hay). El agente lo anota en «Pendientes» con un ID, los pasos, los archivos que toca y cómo probarlo. Después trabaja siguiendo esos pasos.
2. **Al terminar un pedido:** muévelo a «Hecho» con la fecha y el commit, en una línea.
3. **Agente `pato-progreso`.** Llámalo cuando Pato pregunte «qué falta», «cómo vas» o «qué sigue», o después de cerrar 3 pedidos. Mide el tiempo con `python tools/tiempos.py`, actualiza «Tiempos» y vuelve a ordenar el «Plan».
4. **Contesta en español y corto.** Pato usa el iPhone por Remote Control. Después de publicar, recuérdale cerrar JLP por completo y volver a abrirlo.

## Cómo está armado (lo mínimo para no perderse)

- **JLP** (`index.html`): PWA de una sola página. Tracker y Finanzas son iframes que se generan con `python build.py` desde `src/`.
- **Publicar:** `git commit` → `git push` → `ssh pato@192.168.1.110 'cd ~/apps/pato-apps && git pull -q --ff-only'`.
- **Server** (`../servidor-casa/puente/puente.py`, en `/opt/pato-puente`): se sube con `bash subir_puente.sh`. Copia las hojas y el Google Calendar cada 5 min sin gastar tokens.
- **Puente de Google Apps Script:** proyecto «JLP puente» (id 1gpvvyl-Snbsp…, creado 30 nov 2026 porque el viejo «Proyecto sin título» se borró solo; implementación AKfycbx4FVeQ…, versión 1). La clave ya no va en el código: la primera llamada del server la guarda en Propiedades del script (`claveGuardada`). `bridge.gs` local = código actual.
  - En el editor, cambia solo funciones (cortando desde `function eventos(`).
  - Apps Script autoguarda lo que pongas con `setValue`.
  - Después: Implementar → Gestionar → lápiz → Versión nueva.
- **Fede** (`../fede/fede.py`): `servidor.llamar(tool, input)` llama al puente desde la laptop.
- **Seguridad:**
  - No escribir claves ni contraseñas.
  - Los permisos de Google los aprueba Pato.
  - No borrar filas de hojas por índice.
  - Mandar WhatsApp solo si lo pide.

## Pendientes

Cada uno lleva quién lo destraba y una estimación de tiempo (sale del promedio medido: ~3 min por cambio chico y 5–9 min por cambio grande).

### Esperan a Pato
| ID | Pendiente | Qué necesito | Est. |
|---|---|---|---|
| P1 | Pago fallido de Cloudflare de jlpog.app | Que Pato lo pague; si no, se puede caer el dominio del app | — |
| P2 | Suscripciones en Finanzas › Programados: agregar las 6 de Amazon y ElevenLabs, Spotify a $139, Starlink el día 13 | Su «sí» | 10 min |
| P3 | Entrega del Tec del 27 sale doble (tarea + evento) | Decidir: borrar la tarea o dejar las dos | 2 min |
| P4 | Tarea del Tec del domingo 22 (tiene puntito en Canvas) | Captura de Canvas | 3 min |
| P5 | Inscripción MR3001B: hora real (puse 9:00 del 14 dic) | Hora, si se la dan | 2 min |
| P6 | Atajo de Wallet/Apple Pay que anota pagos en Finanzas | Que Pato arme la automatización en el iPhone (ya tiene la guía) | — |
| P7 | Alertas de tarjeta de BBVA en sucursal (ya está en Pendientes del app) | Que vaya a sucursal | — |
| P8 | Impresora 3D fuera del cuarto: arrancar impresiones desde el app, cámara que la vigile y la IA avise o pause si sale mal (19 nov) | Modelo de impresora y dónde queda respecto al server | — |
| P9 | Persiana motorizada (domingo 22 nov): plan en PDF mandado por WhatsApp. Claude debe diseñar placa motor + soporte + tapones (STL), programa del ESP32 (GPIO 25 STEP, 26 DIR, 27 EN, 32/33 finales) y botón Persiana en JLP | Ancho de la ventana y si se atornilla a techo o pared | 60 min |
| P10 | Cyberdeck propio para las vacaciones de invierno: Raspberry Pi 5 + pantalla 7" + batería USB-C + caja impresa en 3D; radio con RTL-SDR y ESP32 (CC1101 + IR). Ya se vio uConsole como alternativa armada | Que llegue invierno; luego armar lista con links y precios | — |
| P11 | **HECHA 24 nov.** Báscula Withings: alta de la app de desarrollador y autorizar una vez (C10, paso 4). Claude hace lo demás en el Chrome de Pato | Su login de Withings en ese Chrome; si sale código o captcha, solo ese paso | 3 min |
| P12 | Guardián: simulacro de la llamada crítica. Hasta entonces `LLAMAR_CRITICO=False`. Pato quiere llamada aunque sea de noche | Su OK para hacer el simulacro | 5 min |

### Probar en el iPhone (hecho, pero Pato no lo ha confirmado)
- Comida por texto y por foto (Fede calcula y guarda).
- Post-its de Ideas: dejar picado mueve, dos toques edita, un toque abre en grande.
- Deslizar para cambiar de pestaña; deslizar hacia abajo para cerrar ventanas.
- Gráficas de déficit y de sueño; cabeceras iguales en todas las pestañas.
- Filtros del calendario y sus puntos de color.
- Editar eventos: calendario, avisos, mover de calendario.
- Acentos neón.

### Para Claude (no esperan a nadie)
| ID | Pendiente | Est. |
|---|---|---|
| C1 | **HECHA 20 nov:** las tareas del calendario se abren al tocarlas (misma ficha que en Pendientes) | — |
| C2 | Fede por voz no conoce Mis comidas ni las recetas (café, sandwich…): pasárselas en su contexto | 10 min |
| C3 | Revisar «Gastado desde el inicio» = 1520.5 en Config de Finanzas | 10 min |
| C4 | Respaldo de Ideas (post-its) en Sheets; hoy solo viven en el teléfono | 20 min |
| C5 | La lista de calendarios del editor de eventos sale de los eventos copiados; un calendario sin eventos en ±2 meses no aparece (atajo, `index.html` abrirEv) | 10 min |
| C6 | **HECHA 20 nov:** Pestaña Cam funcionando. camara.pyw arranca con Windows (acceso directo «Pato cam JLP» en Inicio); probado con cuadro real | — |
| C7 | Fede rápido para cosas fáciles: cerebro rápido (Haiku por API o modelo local) además del Sonnet con manos. Medido 19 nov: cerebro 1.5–5.5 s, ElevenLabs flash 0.3 s, v3 2.7 s por frase | 30 min (espera decisión de Pato) |
| C8 | **HECHA 19 nov (commit 1c45294):** Condotec › Edificio: al tocar un depa se abre su ficha con inquilino y responsable de pago (tocar el nombre abre su WhatsApp; si no hay teléfono, dice «Faltante»), renta, día de pago, entrada, salida, meses pagados, meses que faltan y la lista de pendientes de ese depa (19 nov) | 25 min |
| C9 | **HECHA 23 nov:** Debajo de la gráfica «Déficit de calorías · Últimos 7 días» de Inicio: total de déficit por semana y por mes, en verde si hubo déficit y rojo si comió de más, con kilos aprox (kcal / 7700). Sirve para ver cuánto acumuló y cuánto peso ha bajado | 25 min |
| C10 | **HECHA 24 nov (65a129c):** server `~/apps/pato-withings` (cron de pato cada 10 min) → pestaña «Bascula» → tarjeta en Inicio. Requiere Withings+ (Pato la pagó). App de dev «JLPOG Bascula», callback `http://localhost:8791/` (solo para reautorizar desde la laptop). Báscula Withings (Body Smart): cada mañana que se pese, sus datos se anotan solos en la pestaña «Bascula» de la hoja del tracker y salen en una tarjeta «Báscula» en Inicio de JLP, sin que Pato avise (24 nov) | 45 min |
| C11 | **HECHA 30 nov (4707368), dentro de la Grabadora (C12):** preguntas de Obsidian salen en Grabadora › «Preguntas de Claude»; tocar una y grabar la respuesta. Texto original: **Pedido 30 nov: preguntas y notas de voz.** Las preguntas de `Preguntas abiertas.md` (Obsidian) salen en Pendientes › «Preguntas de Claude». Pato contesta con nota de voz (1 toque para grabar, 1 para mandar) o manda una nota libre sobre cómo trabaja. El sistema la baja, transcribe y la aplica sola: datos de vida → wiki; cómo trabajar → memoria y agentes. La pregunta se marca resuelta y sale de la lista. No WhatsApp | 45 min |
| C12 | **HECHA 30 nov (4707368):** pestaña «Grabar» propia. App sube tramos de 15 s (`grab_*` en puente.py, tablas puente.grabaciones y grab_tramos); `fede/grabadora.pyw` (arranca con Windows, acceso «Pato grabadora JLP») transcribe con Whisper large-v3-turbo GPU (~1 s por tramo), al terminar `claude -p` arma diálogo por persona (inferido por contenido, sin separar voces), resumen, tareas a Tareas (id grab-<id>-<i>) y bibliotecario actualiza el wiki; raw en cerebro/raw/juntas. Voces separadas por audio (30 nov): pyannote segmentation-3.0 ONNX + titanet con sherpa-onnx, umbral 0.5, ~3 s por min; Claude mapea «Voz N» a nombres. Texto original: **Pedido 30 nov: Grabadora de juntas y pláticas.** Botón de micrófono en el app: 1 toque para grabar y 1 para parar (juntas de 30–90 min). Campos opcionales «Con quién» (sugeridos del wiki) y «Descripción». Guarda la transcripción RAW y un resumen con 4 partes: lo que me pidieron a mí, lo que harán los demás, lo que va a pasar y resumen general. Lo que me pidieron se crea como tarea en Pendientes y se actualiza la base de Obsidian. En la app: lista de grabaciones, ver transcripción y quitar una tarea mal creada. Comparte el pipeline de audio de C11, así que va después de C11. El audio se borra al transcribir | 90 min |
| C13 | **Pedido 7 dic (Pato: «Sí, en JLP»):** si el Moto g06 se desconecta más de 5 min, la laptop lo escribe en JLP (Pendientes) como tarea «Moto sin conexión desde…». Si orquestador o bot_clientes siguen caídos tras relanzarlos, lo mismo para cada uno. Cuando vuelve, la tarea se marca Hecha sola. Texto original: «cuando el Moto se desconecte más de 5 min, el vigilante de la laptop debe avisarme en JLP, sobre todo en Pendientes» | 10 min |
| C14 | **IMPLEMENTADA 7 dic, pendiente de que Pato la vea** (deslizado + fade: abre en 280 ms, cierra en 240 ms, se puede invertir a medias). Pedido 7 dic (por voz): el panel de Fede (orilla izquierda) y el de JLP (orilla derecha) se abren y cierran «feo»; quiere una animación suave que entre y salga bonito. Texto original: «también que haya una animación como smooth que se abra rico. Siento que nomás se abre y se cierra feo, Fede» | 10 min |
| C15 | Pedido 7 dic: en Tracker, una especificación de los puntos de hora de dormir, hora de despertar y horas de sueño (se llenan solos con WHOOP), con cuánto vale cada punto y cuándo dan 2 o 1. Texto original: «quiero que salga una especificación de cuántos puntos me da la hora de dormir, hora de despertar y horas de sueño (esos se ponen solos), una descripción de cuánto vale cada punto, cuándo me dan 2 puntos o 1 punto» | 10 min |
| C16 | Pedido 7 dic: quitar la función de Fede del app JLP (pestaña, anillo de arriba a la izquierda, chat y micrófono de voz). Texto original: «Quita la función de Fede en el app de JLPOG. No la he usado y no siento que esté bien que esté ahí.» Lo que usan otras funciones por detrás (Condotec, Tracker, Pendientes, Cam, Grabadora, push) se queda | 10 min |
| C17 | **HECHA 9 dic (cd8e056; sync 7db6a2d):** Pedido 9 dic (F1 guardián, parte server): que siempre diga en tiempo real qué no funciona y qué sí. Tabla `guardia.latidos` (pieza, hora, ok/amarillo/rojo, detalle, intento, próxima acción) y `guardia.episodios` para avisos; herramientas `latido` y `guardia_estado` en el puente; `guardian.py` cada 2 min, sin IA, que revisa latidos y servicios (pato-puente, paginas, túnel, sync WhatsApp, WHOOP, withings), marca piezas calladas y avisa por WhatsApp una vez por episodio y otra al recuperarse. Respeta PARAR y modo mantenimiento. Texto original: «quiero que siempre me diga en tiempo real qué no está funcionando y qué sí» | 15+ min |
| C18 | **HECHA 9 dic (laptop):** Pedido 9 dic (F1, parte laptop): `moto\vigilante.py` manda latidos de laptop viva, app Claude, Moto/adb, orquestador y bot_clientes, y vigila al server sin romper `vigilante_estado.json`. `latido.py <pieza> ok\|fallo "motivo"` para tareas programadas. Va después de C13 | 10 min |
| C19 | **HECHA 9 dic (81dc930, publicado en jlpog.app):** Pedido 9 dic (F1, parte JLP): panel «Guardián» dentro de JLP, no página aparte. Semáforo por pieza, última vez OK, problema y qué se intenta; se refresca solo cada ~30 s. Va después de C16 (ambos tocan `index.html`) | 10 min |
| C20 | Pedido 9 dic (F2, fase después de C17–C19): auto-arreglo con lista blanca de acciones y agente `mecanico`. Solo reinicia lo de la lista; lo demás avisa. **Decisión de Pato:** arregla solo con esa lista blanca. Ya se puede empezar (C17–C19 cerrados) | 15+ min |
| C21 | Pedido 9 dic (F3, fase después de C20): Worker «hombre muerto» en Cloudflare; si ni la laptop ni el server reportan, llamada a Pato por Vapi. Incluye espejo en Cloudflare | 15+ min |
| C22 | **HECHA 9 dic (79a87e9; server 0a72917), publicada; falta que Pato la pruebe en el iPhone.** Pedido 9 dic (Pendientes más claro): (1) cada tarjeta con resumen de una línea; tocarla abre el detalle completo. (2) En el detalle, botones de acción directa: WhatsApp al contacto (wa.me, sin mostrar el número), llamar, Maps, correo o link. (3) Juntar pendientes duplicados; si en su WhatsApp ya se resolvió, marcarlo «parece hecho» para confirmar con un toque. (4) Ideas propias para que la sección se sienta viva. (5) Pedido 9 dic (contador): el «General» de Pendientes pasa a «Semanal» (hechas de lunes a domingo de la semana actual); al picarlo cambia de periodo: Semanal, Mensual, Anual o Historial. Historial es un calendario donde cada día muestra cuántas completó; al picar un día salen cuáles y a qué hora se marcaron (tipo timesheet). Texto original: «me encanta la de pendientes, es de mis cosas favoritas, pero de repente mucho texto» y «hay un número ahí que dice los que ya hice hoy y los que ya se hicieron general» | 15+ min |
| C23 | **HECHA 9 dic (41a53d0), publicada.** Pedido 9 dic (corrige C22, punto 1): en Pendientes el título de cada tarjeta se ve completo, en máximo 2 líneas y sin «…». Hoy `tituloCorto` lo corta a 10 palabras. Texto original: «ahí no me sale completo el título. Yo quiero que me salga completo el título» | 5 min |
| C24 | **HECHA 9 dic (41a53d0), publicada.** El resumen ya lo generaba `pendientes_vivos.py` (Haiku, una vez por hash de texto, cada hora al :17); ahora `index.html` `ajustarTitulos()` lo usa solo si el título completo no cabe en 2 líneas; `_meta_pend` pasa de 60 a 70 caracteres. Pedido 9 dic (sigue de C23): si el título completo no cabe en 2 líneas, la tarjeta muestra un título corto que lo resume fielmente (ej. «Contrato anual Alejandro»); al picarla se ve el texto completo. Texto original: «si no cabe, pues resúmelo… resumidito lo mejor que se pueda. Ya si no, pues yo le pico» | 15+ min |

#### C6 — Cam en vivo
- **Pasos:**
  1. `puente.py`: herramientas `cam_ver` (el app pide el último cuadro y marca «alguien está viendo»), `cam_subir` (la laptop manda el cuadro) y `cam_estado`. Todo en memoria y con la clave de siempre.
  2. `../fede/camara.pyw`: pregunta cada 2 s si alguien ve. Si sí, prende ffmpeg (dshow «Integrated Camera», 640 px, unos 4 cuadros por segundo) y sube el último cuadro. Si nadie ve por 8 s, apaga la cámara.
  3. Arranque con Windows (acceso directo en Inicio).
  4. `index.html`: pestaña Cam con la imagen en vivo y un aviso de «laptop apagada» cuando no llegan cuadros.
- **Probar:** abrir la pestaña Cam en el navegador y ver que la imagen cambia. Al cerrarla, la luz de la cámara se apaga en unos 10 s.
- **Cuidado:** solo con la clave. No se guarda ningún cuadro en disco. La cámara solo se prende mientras alguien está viendo.

#### C8 — Ficha del depa en Edificio
Hoy, al tocar un depa, solo cambia el cuadrito de abajo (`detalleUni` en `index.html`), que muestra el inquilino, la renta y la fecha del contrato. La hoja `hojaUni` es solo para editar.
- **Pasos:**
  1. **Hoja Inquilinos Condotec, pestaña Depas:** hoy tiene las columnas Depa, Estado, Inquilino, Renta mensual, Día de pago, Entrada y Salida. **No hay teléfonos ni responsable de pago.** Con el conector de Google Sheets, agrega al final las columnas «Teléfono», «Responsable de pago» y «Tel. responsable», vacías. No muevas las que ya están.
  2. **`../servidor-casa/puente/puente.py`, `unidades()`:** hoy usa `armar_panel.leer_depas`, que solo lee 5 columnas. Lee además, con `armar_panel.columnas`, las columnas «Día de pago», «Entrada», «Teléfono», «Responsable de pago» y «Tel. responsable», igual que lo hace `armar_mapa` en `../fede/buzon/armar_panel.py`. Por cada depa, agrega `p` = lista de `{nombre, tel, resp, tel_resp, dia, entrada, salida, renta}`, una por inquilino. Deja `q`, `r` y `s` como están, porque `aplicarUni` y `confirmarUni` los usan. Súbelo con `bash subir_puente.sh`.
  3. **`index.html`:** al tocar un depa (el listener de `[data-uni]`, cerca de la línea 1540), abre una hoja nueva, `hojaDepa`. Cópiala de `hojaUni`: misma `.hoja`, misma asa y mismo ✕, y se abre con `hoja(el, true)`. Deja el cuadrito de abajo como está.
     - Por cada inquilino muestra su nombre y su responsable de pago. Si hay teléfono, cada nombre es un `<a href="https://wa.me/52XXXXXXXXXX">`: quita todo lo que no sea número y pon 52 adelante si el número tiene 10 dígitos. Si no hay teléfono, junto al nombre va «Faltante» en gris.
     - Muestra también la renta, el día de pago, la entrada y la salida.
  4. **Meses pagados y meses que faltan:** calcúlalos en el cliente.
     - Meses pagados = meses entre la Entrada y hoy, contando el mes actual solo si el depa está en `pagos.json` (no le llega al app; ver la duda).
     - Meses que faltan = meses entre hoy y la Salida.
     - Si falta la fecha, pon «—».
  5. **Pendientes del depa:** filtra `AG.pendientes` (viene de la herramienta `agenda`, ya cargada) por los que mencionan ese depa en `depas`. Compara con `rotuloUni` y sin acentos, para que «Loft 3» no cuente como «Loft 13». Si no hay, pon «Sin pendientes». Al tocar uno, abre lo mismo que se abre al tocarlo en la pestaña Pendientes.
  6. En la ficha, deja el botón «Cambiar info o estado», que llama a `abrirUni(d)`, y también la pregunta «¿la info está bien?» de los depas por confirmar.
- **Probar:**
  - `servidor.llamar("panel", {"hoy": "2026-11-19"})`: cada unidad trae `p` con `dia`, `entrada` y las claves de teléfono.
  - En el navegador: toca el Loft 3, se abre la ficha y el nombre sin teléfono dice «Faltante». Pon un teléfono de prueba en la hoja, espera la copia de 5 min y revisa que el enlace sea `wa.me/52…`.
  - En el iPhone: tocar el nombre abre WhatsApp en ese chat.
- **Cuidado:**
  - La hoja es de Adrián. Solo agrega columnas al final; no reordenes ni borres filas.
  - En el server, la hoja es de solo lectura.
  - Los teléfonos son datos personales: no los pongas en logs ni en `fede_orden`.
  - Si `unidades()` truena, se cae toda la pestaña Condotec. Si la columna no existe, `columnas` debe regresar «vacío», no un error.
  - No necesita `python build.py`, porque es solo `index.html`.

#### C9 — Totales de déficit por semana y mes, con kilos aprox
Hoy la tarjeta «Déficit de calorías · Últimos 7 días» solo muestra 7 días (`barrasDef` en `index.html`, cerca de la línea 2948). Pato quiere, debajo de esa gráfica, el total de déficit por semana y por mes, verde si hubo déficit y rojo si comió de más, y los kilos aprox.
- **Pasos:**
  1. `../servidor-casa/puente/puente.py`, `resumen(hoy)` (línea ~270): hoy `serieDeficit` solo cubre 7 días. Agrega `semanas` y `meses` con las mismas hojas: por cada semana (lunes a domingo) y cada mes, la suma de los días con dato, cuántos días tienen dato y `kg = suma / 7700`. Súbelo con `bash subir_puente.sh`.
  2. `index.html`, debajo de `barrasDef` (línea ~2948, render en ~2979): dos renglones, «Semana» y «Mes», cada uno con kcal y kg aprox. Verde si la suma es ≥ 0 (déficit), rojo si es negativa (comió de más). Usa los mismos colores que la gráfica.
  3. Si un periodo no tiene días con dato, pon «—» en vez de 0.
- **Probar:** `servidor.llamar("panel", {"hoy": "2026-11-23"})` debe traer `semanas` y `meses`. En el navegador, Inicio: debajo de la gráfica salen los totales. Comprueba una semana a mano: la suma de sus días debe coincidir con la gráfica o con Tracker. En el iPhone: verde y rojo se leen bien, y los kilos aparecen con «aprox».
- **Cuidado:**
  - El déficit es lo que WHOOP dice que quemas, menos lo que anotas en comidas (igual que `serie_def`). Los kilos son aproximados (7700 kcal por kilo).
  - Los días sin comidas anotadas no cuentan (así ya lo hace `serie_def`). Si se cuentan como 0, el total se sesga.
  - Si `resumen` truena, se cae la gráfica de Inicio. Protege el bloque con try y regresa «—».
  - Duda para Pato abajo: semana lunes a domingo o últimos 7 días.

#### C10 — Báscula Withings automática
- **Pasos:**
  1. Carpeta nueva `C:\Users\jlpor\CLAUDE\servidor-casa\withings\`, copiando el patrón de `servidor-casa\whoop\`: `lib.js` (OAuth y `tokens.json`), `autorizar.js` (`url` y `canje`) y `sincronizar.js` (escribe por `http://127.0.0.1:8787/` con `PUENTE_CLAVE` de `/etc/pato-puente.env`, como `whoop\sincronizar.js` línea 38). Withings: authorize `https://account.withings.com/oauth2_user/authorize2` (scope `user.metrics,user.info`); token `POST https://wbsapi.withings.net/v2/oauth2` con `action=requesttoken` (el refresh rota en cada uso, el access dura 3 h); medidas `POST https://wbsapi.withings.net/measure` con `action=getmeas`, `category=1`, `lastupdate`. Tipos: 1 peso kg, 6 grasa %, 8 masa grasa kg, 5 masa libre de grasa, 76 músculo kg, 77 agua kg, 88 hueso kg, 11 pulso, 170 grasa visceral, 226 metabolismo basal, 155 edad vascular, 91 velocidad de onda de pulso. Valor = `value × 10^unit`.
  2. `servidor-casa\puente\puente.py`, línea 23 (mapeo de pestañas de la hoja `1L90iaeKk…`): agregar la pestaña «Bascula», un renglón por pesada (fecha, hora, peso, grasa %, músculo, agua, visceral…), sin duplicar por `grpid`. Así pasa a Postgres. Subir con `bash subir_puente.sh`.
  3. Timer `pato-withings` cada 10 min en el server, con código en `/opt/pato-withings`, igual que `pato-whoop` (`servidor-casa\puente\paginas.sh`, líneas 35–62).
  4. Alta de la app de desarrollador en developer.withings.com: Claude lo hace en el Chrome de Pato. Pato solo mete su login y autoriza una vez (P11).
  5. `index.html`: tarjeta «Báscula» en Inicio, junto a la gráfica de déficit (línea ~775), con la última pesada (peso, grasa, músculo, agua, visceral) y la tendencia de 7 y 30 días. Herramienta del puente que la sirva en el panel (`panel`, junto a `seriePasos`).
- **Probar:** Pato se pesa; en ≤10 min aparece el renglón en la hoja «Bascula» y la tarjeta en Inicio de JLP. Revisar con `servidor.llamar("panel", {"hoy": "2026-11-24"})` que traiga la última pesada. En el iPhone, cerrar JLP por completo y volver a abrirlo.
- **Cuidado:**
  - No escribir `client_secret` ni tokens en el repo: `config.json` y `tokens.json` fuera de git (revisar `.gitignore`).
  - No borrar filas de la hoja.
  - Son datos de salud: no ponerlos en logs ni en `fede_orden`.
  - Si Withings falla, la tarjeta dice «—» y no tumba Inicio.

#### C11 — Preguntas de Claude y notas de voz (propuesta; el arquitecto la valida)
Pedido de Pato del 30 nov, textual: «que las preguntas sean por el app de JLPOG, dentro de Pendientes quiero que pueda subir voice note de voz diciendote las dudas que tienes para ir mejorando continuamente la memoria y temas de cómo trabajo yo». Aclaración: «cuando tenga ratos libres te mando el VN y de ahí tú lo bajas y la info ya la tienes tú toda para actualizarla». Hoy hay 44 preguntas por confirmar en `C:\Users\jlpor\CLAUDE\gemelo-digital\cerebro\wiki\conceptos\Preguntas abiertas.md`. Ya no se mandan por WhatsApp (se cancela `gemelo-digital\automatizacion\preguntas-domingo.ps1`; su estado está en `cerebro\estado\preguntas-enviadas.md`).

- **Pasos:**
  1. **Preguntas a la hoja (server):** `../servidor-casa/puente/puente.py`, mapeo de pestañas (línea 23): pestaña nueva «Preguntas». Un script nuevo `../servidor-casa/puente/preguntas.py` lee `Preguntas abiertas.md` del repo del cerebro (en el server, ya sincronizado por git) y deja una fila por pregunta: id estable, pregunta, prioridad, estado (abierta / resuelta), fecha. Corre en la ingesta de 05:00 y 17:00 y al sincronizar. No borra filas por índice.
  2. **Pestaña Notas (hoja):** pestaña nueva con una fila por nota: id, tipo (respuesta o libre), id de pregunta (si es respuesta), id de archivo en Drive, fecha, estado (pendiente, procesada, error) y resumen corto. Herramientas nuevas en `puente.py`: `preguntas` (lista las abiertas), `nota_subir` (recibe audio en base64, máx. 2 min, guarda en Drive y crea la fila) y `nota_marcar` (cambia el estado).
  3. **`bridge.gs` (Apps Script):** acción nueva `subirAudio` que guarda el archivo en la carpeta de Drive «JLP Notas de voz» y devuelve su id; acción `bajarAudio` para que la laptop lo descargue. Cambia solo funciones nuevas, sin tocar `eventos` ni `tareasCal`. Publicar versión nueva. `bridge.gs` local no tiene la clave real.
  4. **`index.html`:** sección «Preguntas de Claude» arriba en Pendientes, con una tarjeta por pregunta. Botón de micrófono con `MediaRecorder` (mp4 en iPhone; `MediaRecorder.isTypeSupported` elige el formato). Al soltar, sube con `servidor.llamar("nota_subir", …)`. Botón «Nota libre» para grabar sin pregunta. Al contestar, la pregunta sale de la lista hasta que el worker la marque resuelta.
  5. **Worker en la laptop (BONBOLBI, Tarea programada cada 5 min), en `C:\Users\jlpor\CLAUDE\fede\` o `gemelo-digital\automatizacion\`:** busca notas pendientes (`servidor.llamar`), baja el audio (`bajarAudio`), transcribe con Whisper (como `ver_reel.py`), guarda la transcripción en el cerebro y corre `claude -p` con dos roles: `bibliotecario` para datos de la vida de Pato (wiki) y `analizador` para cómo trabaja (memoria en `C:\Users\jlpor\.claude\projects\C--Users-jlpor-Documents\memory\` y agentes). Luego marca la pregunta resuelta en `Preguntas abiertas.md` y en la hoja, y la nota como procesada. Si falla, la nota queda en error y se reintenta.
- **Probar:**
  - `servidor.llamar("preguntas", {})` trae las 44 abiertas.
  - En el navegador: Pendientes muestra «Preguntas de Claude»; graba una nota de prueba corta y revisa que aparezca una fila pendiente en la pestaña Notas.
  - Corre el worker a mano: la nota pasa a procesada, aparece la transcripción en el cerebro, la pregunta sale de la lista y el cambio llega a memoria o wiki.
  - En el iPhone: cerrar JLP por completo, volver a abrirlo, grabar y mandar en 2 toques. Pato debe ver «Enviada» y luego la pregunta desaparecer.
- **Cuidado:**
  - Son datos personales: no poner la transcripción ni el audio en logs ni en `fede_orden`.
  - El audio va en Drive: que Pato apruebe los permisos de Drive y decida si se borra después de transcribir.
  - El worker corre en la laptop; si está apagada, las notas esperan en la cola (no se pierden).
  - Apps Script tiene límite de tamaño por llamada: por eso el máximo es 2 min.
  - Los cambios a la memoria del agente y al wiki se hacen con revisión, no a ciegas: el worker escribe un resumen de lo que cambió en la fila de la nota.
  - No se manda ningún WhatsApp.

#### C13 — Aviso en Pendientes cuando el Moto o un bot se cae (pedido 7 dic)
Hoy `avisar_caida()` en `moto\vigilante.py` (línea 71) solo escribe log. Pato quiere verlo en JLP, que usa a diario.
- **Pasos:**
  1. `C:\Users\jlpor\CLAUDE\moto\vigilante.py`: en `avisar_caida(que, desde)` agrega una llamada a una función nueva `tarea_aviso(id, texto)`. Usa el mismo HTTPS que `fede\servidor.py` (`https://api.jlpog.app/`, User-Agent «Fede/4», clave en `fede\clave_servidor.txt`; no imprimir la clave). Timeout 10 s y `try`: si falla, solo log.
  2. Alta: tool `append_values`, `spreadsheetId` = Tracker `1L90iaeKk-U3Y7siZ4h7pFOfguUrEbK4IVvqk1YEuFFM`, `range` `Tareas!A:J`, fila `[id, "Moto sin conexión desde HH:MM", detalle, 1, "", "", "pendiente", "", "'<ahora>", "'<hoy>"]` (mismo formato que `enviarCola` en `index.html` ~1813). ID fijo: `vig-moto-<desde>` o `vig-bot-<nombre>-<desde>`, así no se duplica.
  3. Quitar: al volver (Moto conectado o bot vivo), `get_values` `Tareas!A:A` para buscar la fila del id y `update_values` `Tareas!G{n}:H{n}` con `["hecha", "<ahora>"]`. No borrar filas.
  4. Umbral: el aviso del Moto sale solo cuando `moto_caido_desde` tiene más de 5 min. Los bots salen al relanzarlos y si siguen caídos en la siguiente pasada.
- **Probar:**
  - `python vigilante.py --seco` no escribe nada en JLP.
  - Apagar el Wi-Fi del Moto más de 6 min: aparece la tarea en Pendientes de JLP (Hoy). Volver a conectarlo: queda Hecha.
  - En el iPhone: cerrar JLP por completo y abrirlo.
- **Cuidado:**
  - La vía es el mismo puente público (`api.jlpog.app`), no Tailscale. El puerto 8787 solo existe dentro del server (127.0.0.1), así que la laptop no lo alcanza.
  - La pestaña Tareas está en pausa hacia Google Sheets (`PAUSA_TAREAS`, hasta mañana 8:00). La fila sí entra a Postgres y la app la lee de ahí, pero no usar `tareas_reparar` desde aquí.
  - Sin teléfonos ni claves en el texto de la tarea.
  - Si la laptop o internet están apagados, no se avisa. Eso va como duda abajo.
- **Opción para Pato:** la app ya recibe notificaciones push (`sw.js`, llaves de la Cam en `fede\cam_vapid.json`). Se puede mandar también un push al celular, pero solo con su «sí».

#### C14 — Animación suave del panel de Fede y de JLP (pedido 7 dic)
Los dos paneles de la orilla usan la misma clase `Panel` en `orbe.pyw`: la izquierda es la ventana de Fede (`vista=lateral`) y la derecha es la app JLP. Hoy entran y salen en 8 pasos de 12 ms, así que se ven como salto.
- **Pasos:**
  1. Copiar `fede\orbe.pyw` a `fede\orbe.pyw.antes-suave` antes de tocar nada (así lo hace Fede en sus cambios).
  2. `fede\orbe.pyw`, `Panel._mostrar` (línea ~377): cambiar el `for k in range(1, 9)` y la curva `1-(1-k/8)**2` por unos 20–24 pasos con ease-out cúbico (`1-(1-t)**3`), y una duración total de unos 250 ms. Mantener `desde`, `HWND_TOPMOST` y el `0x0040` como están.
  3. `fede\orbe.pyw`, `Panel._esconder` (línea ~393): igual, con ease-in-out (`t*t*(3-2*t)`) para que salga suave y no de golpe al final. Mantener `hasta` (justo afuera del monitor) y el `0x0010`.
  4. Reiniciar el orbe: lo lanza `fede.py` (línea ~4387, `pythonw orbe.pyw`), así que basta con reiniciar Fede, o cerrar `pythonw` de `orbe.pyw` y volver a abrirlo.
- **Probar:**
  - En la laptop: pasar el mouse a la orilla derecha (abre JLP) y luego a la izquierda (abre Fede). Entra y sale en unos 250 ms, sin tirón al final ni parpadeo.
  - Medir con `time.perf_counter()` dentro de `_mostrar` y `_esconder` (script suelto, no en `orbe.pyw`): que tarden 200–300 ms.
  - Pato confirma a ojo, en la laptop. No aplica al iPhone.
- **Cuidado:**
  - Es solo Windows: no tocar `hub.html` ni JLP.
  - Más pasos de los necesarios pueden parpadear si Edge redibuja lento; si pasa, bajar a 16.
  - No cambiar `adoptar`, `_crear` ni `ocupado`: evitan abrir dos paneles y que se peleen las animaciones.
  - Duda para Pato abajo: ¿le pasa en los dos lados o solo en uno?

#### C15 — Explicación de los puntos del Tracker (pedido 7 dic)
Hoy las reglas solo están en el código (`RULES` y `ptsDormir`, `ptsDespertar`, `ptsSueno` en `src/tracker.html`) y en la pantalla solo sale «Se llena solo con WHOOP». Reglas exactas actuales:
- **Hora de dormir** (`ptsDormir`, línea 554; `RULES.dormir`, línea 489): **2 pts** de 9:30 a 11:00 PM (incluye las 11:00 PM); **1 pt** de 11:00 PM a 12:30 AM; **0 pts** fuera de eso.
- **Hora de despertar** (`ptsDespertar`; `RULES.despertar`): **CAMBIÓ 7 dic** a **2 pts** de 6:00 a 8:15 AM (incluye 8:15); **1 pt** de 8:15 a 10:00 AM (incluye 10:00); **0 pts** fuera (antes de 6:00 o después de 10:00). Antes era 5:30–6:30 = 2 y 6:30–7:30 = 1. Los puntos no se guardan: se recalculan al vuelo con la hora guardada, así que los días pasados también cambian.
- **Horas de sueño** (`ptsSueno`, línea 583; `RULES.sueno`, línea 504): **2 pts** con 7 h o más; **1 pt** de 6 h a menos de 7 h; **0 pts** con menos de 6 h.
- Cada categoría vale como máximo 2 pts (`CMAX`, línea 506).
- **Pasos:**
  1. `src/tracker.html`, `renderRows` (líneas 1131–1138): en las filas de dormir, despertar y sueño, agrega un botón ⓘ que abre una tarjeta corta con su regla. Ojo: son filas fijas (`info:true`), así que el ⓘ no debe disparar nada más.
  2. `src/tracker.html`, debajo de las filas: un bloque plegable «Cómo se ganan los puntos» con las tres reglas de arriba y, si Pato quiere, las demás (ejercicio, comida, suplementos). Arma los números desde `RULES` para que no haya dos fuentes.
  3. Corre `python build.py` para regenerar `tracker/index.html`. No toques `index.html` de JLP.
  4. Publica como dice «Cómo está armado»: `git commit` → `git push` → `ssh pato@192.168.1.110 'cd ~/apps/pato-apps && git pull -q --ff-only'`.
- **Probar:**
  - Navegador, Tracker: tocar ⓘ de dormir y ver «9:30–11:00 PM = 2 pts; 11:00 PM–12:30 AM = 1 pt». Lo mismo con despertar y sueño.
  - Revisar que los números del texto coincidan con los de `RULES`.
  - iPhone: cerrar JLP por completo, volver a abrirlo y revisar el bloque en Tracker.
- **Cuidado:**
  - Solo se muestran las reglas; no cambies ningún umbral.
  - Dormir y despertar salen de WHOOP, así que el texto no debe prometer que Pato los pone a mano.
- **Duda para Pato:** (1) despertar antes de 5:30 da 0 pts hoy, ¿así está bien? (2) «cuánto vale cada punto»: ¿quieres cuántos pts suma cada categoría (máximo 2) o qué significa un punto en el total del día?

#### C16 — Quitar Fede del app JLP (pedido 7 dic)
Lo que se quita es solo la UI de Fede en `index.html`: la pestaña «Fede», el anillo de arriba a la izquierda, el chat y el micrófono de voz. NO se quita lo que usan otras funciones por detrás: `fede_orden` (palomear o editar pendientes de Condotec, Atención, depas), `fede_analizar` y `fede_resultado` (calificar tareas, calcular comida en Tracker), `fede_charla` (solo lo usaba el chat).
- **Pasos:**
  1. `index.html`, CSS: quitar `.fede-flota`, `.fede-dice`, `.callar` (líneas 62–77), la sección Fede (79–99: `#v-fede`, `.fede-estado`, `.globo.fede`, `.atajos-fede`), `#v-fede` en las líneas 36 y 776, y la regla `.fede-flota` de la media query (765–766). Antes de quitar `.logo` (51, 66–68) revisa con grep que nada más lo use.
  2. `index.html`, HTML: quitar `<span class="hueco-logo">` (919), la vista `#v-fede` (1086–1095) y el bloque `#fedeFlota` (1255–1260).
  3. `index.html`, JS: quitar el bloque del anillo (3059–3261, desde «El anillo de Fede (logo)»); el bloque del chat (2573–2619: `LSF`, `FEDE`, `escF`, `pintarFede`, `cargarFede`, `mandarFede` y sus listeners); en `ORDEN`, `NOMBRE` y `DEF` (1305–1306) quitar «fede»; en `vistas` (2412) quitar `fede:`; en `refrescar` (2567) quitar la línea de «fede». Después, la carpeta `voz/` (solo la usa el anillo) se puede borrar.
  4. Margen del logo en Tracker y Finanzas embebidos: `build.py` líneas 188–190 (regla `html.embed .top-l{padding-left:74px}`). Quita el `padding-left` extra y corre `python build.py`, que regenera `tracker/` y `finanzas/`. Es opcional; si no, queda un hueco de 74 px.
  5. Solo textos (opcional, Pato decide): «Fede» visible en lo que se queda. En `index.html`: 1059, 1129, 1442–1495, 1840–1875, 2087, 2126–2177, 2210–2236 («Enviando a Fede…», «No llegó a Fede»). En `src/tracker.html`: 1530–1607 («Fede está calculando…», «Fede lo calcula»). Cambiar el texto, no la función.
- **Probar:**
  - Navegador: abrir `index.html`; consola sin errores (sobre todo `ReferenceError`); deslizar entre pestañas sin caer en una vacía.
  - iPhone: cerrar JLP por completo y volver a abrirlo. Inicio sin anillo ni hueco; no hay pestaña Fede. Palomear un pendiente de Condotec sigue funcionando; Condotec, Ideas, Cam y Grabadora abren igual.
  - Tracker: escribir una comida y tomar una foto siguen calculando (usan `fede_analizar` por detrás).
- **Cuidado:**
  - No borrar `fede_orden`, `fede_analizar`, `fede_resultado` ni `fede_charla` del server ni de `../servidor-casa/puente/puente.py`.
  - No tocar `camVer` (Cam), la Grabadora (su propio `MediaRecorder`) ni `sw.js` (push).
  - Hay dos variables `FEDE`: `let FEDE` (chat, `index.html` 2575) y `const FEDE` de `src/tracker.html` 1481 (bandera de Tracker). No confundirlas.
  - C14 (animación del panel de Fede) está en `../fede/orbe.pyw` de la laptop, no en este app: no cambia.
  - Publicar: `git commit` → `git push` → `ssh pato@192.168.1.110 'cd ~/apps/pato-apps && git pull -q --ff-only'`. Después, cerrar y abrir JLP en el iPhone.
  - Duda para Pato: ¿también se quita la comida por texto y foto del Tracker (la calcula Fede por detrás), o solo la pestaña y el anillo?

#### C17 — Guardián del server (F1, pedido 9 dic)
**HECHA 9 dic** (cd8e056 en servidor-casa; sync.mjs 7db6a2d en /opt/pato-whatsapp). Pasos de abajo como referencia.
Hoy no hay nadie que diga en JLP qué pieza falla. El guardián junta los latidos de la laptop y del server, y revisa los servicios sin gastar tokens.
- **Pasos:**
  1. `../servidor-casa/puente/puente.py`: esquema `guardia` en Postgres. `latidos` (pieza, hora, estado, detalle, intento, próxima acción) y `episodios` (id, pieza, abierto, aviso de inicio, aviso de cierre). Herramientas `latido` (escribe) y `guardia_estado` (lee). Nada de la hoja de Google. Súbelo con `bash subir_puente.sh`.
  2. Nuevo `../servidor-casa/puente/guardian.py`, sin IA: revisa `latidos` vencidos (pieza que pasó su plazo = callada) y el estado de pato-puente, paginas, túnel, sync WhatsApp, WHOOP y withings. Si existe el archivo PARAR o el modo mantenimiento, no avisa.
  3. Episodios: abre uno al pasar a rojo y avisa por WhatsApp una vez. Al volver a ok avisa «recuperado» y cierra el episodio. No repite el aviso en cada pasada.
  4. Timer `pato-guardian` cada 2 min en el server, igual que `pato-whoop` (`paginas.sh`, líneas 35–62).
- **Probar:**
  - `servidor.llamar("guardia_estado", {})` trae las piezas con su estado.
  - Parar `pato-whoop` a mano: en ≤ 6 min sale un episodio abierto y un aviso. Volver a arrancarlo: llega el aviso de recuperado.
- **Cuidado:**
  - Toca el server y el WhatsApp: antes de tocarlo, `arquitecto` revisa `arquitectura\mapa-del-sistema.md`, y al terminar se actualiza el mapa.
  - Si el Moto está caído, el aviso por WhatsApp no sale. Por eso el aviso de la laptop va también a Pendientes (C18).
  - Sin teléfonos ni tokens en logs ni en `fede_orden`.
  - Duda para Pato: ¿a qué WhatsApp llega el aviso y cuántos minutos sin latido quieres para marcar rojo?

#### C18 — Latidos desde la laptop (F1, pedido 9 dic)
- **Pasos:**
  1. `C:\Users\jlpor\CLAUDE\moto\vigilante.py`: función `latido(pieza, estado, detalle)` por HTTPS a `https://api.jlpog.app/`, con el mismo patrón de `fede\servidor.py` (User-Agent «Fede/4», clave en `fede\clave_servidor.txt`, no imprimirla). Timeout 10 s y `try`: si falla, solo log. Piezas: laptop viva, app Claude, Moto/adb, orquestador, bot_clientes.
  2. `vigilante.py`: vigila al server con `guardia_estado` o con la respuesta de pato-puente. Si no contesta, marca el server en rojo. Agrega campos nuevos a `vigilante_estado.json` sin quitar los que ya usa.
  3. Nuevo `C:\Users\jlpor\CLAUDE\moto\latido.py <pieza> ok|fallo "motivo"`: manda un latido. Para tareas programadas; sin ventana (usar `oculto.vbs`).
  4. `avisar_caida()` (línea 71) y C13: el Moto o bot caído sale como latido rojo y también como tarea. Usar una sola ruta: `tarea_aviso` de `puente.py` (línea ~314). Si C13 no está hecho, hacer C13 primero.
- **Probar:**
  - `python vigilante.py --seco` no escribe nada.
  - Apagar el Wi-Fi del Moto más de 6 min: en `guardia_estado` sale «moto» en rojo. Volver a conectarlo: queda ok.
  - `python latido.py prueba ok "hola"` aparece en `guardia_estado`.
- **Cuidado:**
  - Toca el Moto: pasa por `arquitecto` y el mapa del sistema, como en C17.
  - Sin claves en logs. No tocar `PARAR` ni `lanzar.ps1`.
  - Si la laptop está apagada no hay latidos; eso lo ve el guardián del server por ausencia.

#### C19 — Panel Guardián en JLP (F1, pedido 9 dic)
- **Pasos:**
  1. `index.html`: tarjeta «Guardián» en Inicio, junto a la Báscula. Semáforo por pieza (verde, amarillo, rojo), hora del último OK, problema y qué se intenta. No es pestaña nueva.
  2. Llama `servidor.llamar("guardia_estado", {})` cada 30 s, solo con la pestaña visible. Si falla, dice «sin datos» y no tumba Inicio.
  3. Tocar una pieza en rojo abre su detalle: episodio abierto y intento.
- **Probar:**
  - Navegador: abrir `index.html`, consola sin errores. Parar un servicio y ver el rojo en ~30 s.
  - iPhone: cerrar JLP por completo y volver a abrirlo.
- **Cuidado:**
  - Solo cambia `index.html`; no hace falta `python build.py`.
  - Espera a C16 para no pisar el mismo bloque de Inicio.
  - No tocar `camVer` (Cam) ni `sw.js`.

#### C20 — Auto-arreglo con lista blanca (F2, pedido 9 dic)
- **Pasos:**
  1. En `guardian.py`: lista blanca de acciones que puede hacer solo (p. ej. reiniciar un timer caído) y tope de reinicios por hora para no hacer bucles.
  2. Agente `mecanico` recibe el episodio y solo ejecuta lo de la lista. Lo demás sigue como aviso.
  3. Cada acción queda en `episodios` con su resultado.
- **Probar:** matar un timer de la lista: se reinicia y queda registrado. Uno fuera de la lista: solo avisa.
- **Cuidado:** nada de datos de la hoja ni de Google; respeta PARAR; C17–C19 ya cerrados (9 dic), se puede empezar.
- **Decisión de Pato (9 dic):** arregla solo con lista blanca.

#### C21 — Worker «hombre muerto» con llamada (F3, pedido 9 dic)
- **Pasos:**
  1. Worker en Cloudflare que recibe latidos de la laptop y del server en un plazo fijo.
  2. Si ninguno llega en ese plazo, llama a Pato por Vapi (ver `gemelo-digital\cerebro` «Llamadas por Vapi»).
  3. Cuando vuelve el latido, la llamada no se repite.
- **Probar:** apagar la laptop y el server (o simularlo) y ver la llamada dentro del plazo. Antes, una llamada de prueba con su «sí».
- **Cuidado:** llamada real a Pato; los tokens los pone Pato. No empezar hasta cerrar C20.
- **Espejo en Cloudflare (pedido 9 dic):** Pato no detalló qué replicar. Que `arquitecto` lo defina antes de tocarlo (es parte de C21, no de C20).

#### C22 — Pendientes más claro: resumen, acciones directas, duplicados (pedido 9 dic)
- **Pasos:**
  1. `index.html`, `pintarTareas` (línea ~1699): cada tarjeta muestra solo una línea (título recortado con «…»). El texto largo y los datos van al detalle. Revisar también los pendientes de agenda (`pendientesAG`, línea ~1408).
  2. `index.html`, `abrirTarea` (línea ~1917): el detalle completo con botones de acción directa: WhatsApp con `wa.me/52…` (quitar todo lo que no sea número, como `waDe`; el número no se escribe en pantalla), llamar con `tel:`, Maps, correo con `mailto:` y link. Reusar el patrón de `dp-wa` (línea ~2001). Si no hay dato, el botón no sale.
  3. `../servidor-casa/puente/puente.py` (pestaña Tareas, línea 29; `tareas_para_cal`, línea ~740): detectar duplicados por texto parecido y contacto. Juntarlos marcando la fila repetida por id (sin borrar filas, sin reordenar la hoja). Súbelo con `bash subir_puente.sh`.
  4. «Parece hecho»: `../servidor-casa/whatsapp/sync.mjs` (corrida por hora) marca el pendiente como «parece hecho» cuando el chat dice que ya se resolvió. No lo cierra: Pato confirma con un toque en `index.html` (cambia el estado por id).
  5. Ideas propias para que se sienta viva (p. ej. contador de hoy, orden por urgencia, tarjeta de «lo que sigue»). El arquitecto propone la lista corta; Pato elige antes de programar.
  6. **Contador Semanal / Mensual / Anual / Historial (pedido 9 dic):** `index.html`, bloque `.tar-gen` (línea 1024: `tarNum` y `tarBarra`) y `pintarTareas` (líneas ~1710–1717, donde hoy se llena `tarNum`). Hoy «General» cuenta toda la lista; cámbialo a «Semanal» con las tareas con `hecha` de lunes a domingo de la semana actual. Al picar el número, un selector con Semanal, Mensual, Anual e Historial. Mensual y Anual usan el mismo campo `hecha`. Historial: calendario (copia el patrón de la hoja de Condotec, clases `cc-dia`, línea ~435). Cada día muestra cuántas se completaron; al picarlo, lista cada tarea con su hora (de `hecha`), como timesheet. Sale de `TAR`, ya cargada: no toca el server ni la hoja.
- **Probar:**
  - Navegador, Pendientes: cada tarjeta ocupa una línea; tocarla abre el detalle completo.
  - Navegador, contador: el número dice «Semanal» y suma lo hecho de lunes a hoy. Picar cambia a Mensual, Anual e Historial. En Historial, un día con tareas muestra su número; al picarlo salen las tareas con su hora. La suma de la semana debe coincidir con las hechas que se ven en la lista.
  - En el detalle, WhatsApp abre `wa.me/52…`, llamar abre `tel:`, Maps y correo abren su app. Revisar que ningún teléfono aparezca como texto.
  - Duplicado de prueba: se junta en una sola tarjeta. Pendiente con «parece hecho»: aparece el botón para confirmar con un toque.
  - iPhone: cerrar JLP por completo y volver a abrirlo.
- **Cuidado:**
  - No escribir directo en la hoja de Google de JLP. Usar el puente y Postgres (regla de `jlp-escribir-por-puente`).
  - Fede lee las tablas de pendientes y WhatsApp: no cambiar nombres de columnas ni el formato de las filas.
  - No mostrar teléfonos en la app; solo van dentro del enlace `wa.me` o `tel:`.
  - `sync.mjs` es el WhatsApp del server: antes de tocarlo, `arquitecto` revisa `arquitectura\mapa-del-sistema.md`, y al terminar se actualiza el mapa.
  - Si `tareas_para_cal` o la pestaña truenan, se cae Pendientes. Protege el bloque nuevo con try.
  - Publicar (commit, push y pull en el server) solo con el OK de Pato.
  - Historial depende de que `hecha` guarde la hora. Si las tareas viejas solo tienen fecha, mostrar «sin hora» y no inventarla.
  - Solo cambia `index.html`; no hace falta `python build.py`.
- **Duda para Pato:** (1) ¿«parece hecho» debe salir solo cuando el chat dice «ya», «listo» o algo claro, o también con señales más flojas? (2) ¿El contador (Semanal, Mensual, Anual, Historial) cuenta también los pendientes de Condotec y de WhatsApp que se palomean, o solo tus tareas?

#### C23 — Título completo en la tarjeta de Pendientes (corrige C22, pedido 9 dic)
Hoy `tituloCorto(t, m)` en `index.html` (línea 1779) regresa el resumen de `m.r` o, si no hay, corta a 10 palabras y pone «…» (línea 1784). El CSS ya deja 2 líneas (`.tarea .txt b.una`, línea 712), así que el «…» sale de la función, no del CSS.
- **Pasos:**
  1. `index.html`, `tituloCorto` (líneas 1779–1785): quitar el corte a 10 palabras y el «…». Regresar el texto completo con los espacios normalizados.
  2. `index.html`, `pintarTareas` (línea ~1786, donde se pone la clase `una` al título): dejar el título en 2 líneas con `b.una` (ya existe en el CSS).
  3. Revisar que no se corte a media palabra: `overflow-wrap:anywhere` ya está en la línea 712.
  4. No hace falta `python build.py`; solo `index.html`. Publicar como dice «Cómo está armado».
- **Probar:**
  - Navegador, Pendientes: una tarea larga ocupa máximo 2 líneas y, si cabe, no tiene «…».
  - iPhone: cerrar JLP por completo, volver a abrirlo y revisar que la etiqueta «hoy toca» se ve igual que antes.
- **Cuidado:**
  - Pato aprobó la etiqueta encerrada de «hoy toca»: no cambiar su estilo.
  - Si el título no cabe en 2 líneas, el CSS pone «…» mientras no exista C24. Es aceptable («ya si no, yo le pico»).
  - El detalle (`abrirTarea`, línea ~2037) ya muestra el texto completo: no tocarlo.
  - No tocar el server ni la hoja.

#### C24 — Título corto generado si no cabe (sigue de C23, pedido 9 dic)
`tituloCorto` ya lee `m.r` si existe, pero `puente.py` no llena ese campo para las tareas (solo hay `resumen` en la agenda, línea ~1131). Hoy no hay resumen y siempre cae al corte.
- **Pasos:**
  1. Generar el resumen una vez por tarea, al crearla o cambiar su texto: un `claude -p --model haiku` corto en la laptop, que pida una frase fiel de máximo 40 caracteres y no invente nada. Sin IA en el server.
  2. `../servidor-casa/puente/puente.py`: guardar el resumen en la meta de la tarea por id, en el campo `r`, con una herramienta nueva (`tarea_resumen`). No borrar ni reordenar la pestaña Tareas.
  3. `index.html`, `tituloCorto` (línea 1779): si el texto completo no cabe en 2 líneas, usar `m.r`. Medirlo después de pintar (`scrollHeight > clientHeight`) o con un umbral de caracteres. Si no hay `m.r`, dejar las 2 líneas con «…».
  4. `index.html`, `abrirTarea` (línea ~2037): el detalle siempre con el texto completo, sin cambios.
- **Probar:**
  - `servidor.llamar("panel", {"hoy": "2026-12-09"})`: una tarea nueva trae `r`.
  - Navegador: una tarea larga sale con el resumen corto, y al tocarla abre el texto completo.
  - iPhone: cerrar JLP por completo y volver a abrirlo; un título como «Contrato anual Alejandro» aparece en la tarjeta.
- **Cuidado:**
  - Toca el server: si el resumen se guarda en Postgres, revisar que `tareas_para_cal` no cambie su formato.
  - El resumen se genera al crear o editar, no en cada carga de la app (gasto mínimo).
  - Si el resumen falla, la tarjeta se queda con 2 líneas; no tumba Pendientes. Protege con try.
- **Duda para Pato:** ¿el resumen lo hace Claude (Haiku, una vez por tarea, muy barato) o basta el recorte automático por palabras, sin IA?

#### C12 — Grabadora de juntas y pláticas (pedido 30 nov)
Comparte con C11 el pipeline de audio → transcripción (Whisper) → Claude. Hacer después de C11 y reutilizar su subida de audio, su worker y su límite por llamada. Lo que sí es nuevo: la grabación larga, el resumen en 4 partes y las tareas.
- **Pasos:**
  1. `index.html`: botón de micrófono fijo (pestaña propia «Grabadora» o botón junto al anillo de Fede). Base: el `MediaRecorder` que ya existe en la línea ~2723 (Fede). Graba en tramos de unos 5 min, cada tramo se sube y se libera de memoria. Antes de grabar, campos opcionales «Con quién» (sugiere nombres de `gemelo-digital\cerebro\wiki\personas\` vía `index.md`) y «Descripción». Aviso: «no bloquees la pantalla».
  2. `../servidor-casa/puente/puente.py`, mapeo de pestañas (línea 23): pestaña nueva «Grabadora», una fila por grabación (id, fecha, con quién, descripción, estado pendiente/transcrita/lista/error, resumen corto). Herramientas: `grabar_subir` (tramos en base64, mismo tope que `nota_subir`), `grabaciones` (lista), `grabacion_ver` (transcripción y resumen) y `grabacion_estado` (cambia el estado por id, p. ej. «Quitada»). No borrar filas por índice. Súbelo con `bash subir_puente.sh`.
  3. Worker en la laptop (el de C11, en `gemelo-digital\automatizacion\` o `fede\`): une los tramos, transcribe con Whisper, guarda el RAW en `gemelo-digital\cerebro\raw\juntas\AAAA-MM-DD <titulo>.md` y corre `claude -p` con `bibliotecario` para sacar las 4 partes en JSON. Luego escribe el resumen en la fila de la hoja, pasa personas, proyecto y decisiones a `wiki\`, y borra el audio. Marca la grabación como «lista» para no crear tareas dos veces.
  4. Tareas: lo que le pidieron a JLP se agrega a la pestaña «Tareas» del Tracker con las columnas de hoy (A ID, B Tarea, C Detalle, D Nivel 1–5, E Tiempo, F Orden, G Estado, H Hecha, I Agregada) y col J Fecha si se dijo. Nivel y Tiempo los pone el agente como hace Fede (hoy no encontré en `fede\` una función que cree tareas; revisar antes de escribir). ID nuevo, sin reusar.
  5. `index.html`: lista de grabaciones (fecha, con quién, resumen corto). Tocar una abre su ficha con: transcripción RAW colapsada; resumen general; «Lo que me pidieron a mí»; «Lo que harán los demás»; «Lo que va a pasar». Cada tarea creada tiene botón «Quitar», que cambia su estado a «Quitada» por id.
- **Probar:**
  - Grabar 1 min de prueba y decir «Pato, mándame el reporte el viernes»: debe salir una fila «pendiente», luego «lista» con las 4 partes y una tarea con fecha del viernes en Pendientes.
  - `servidor.llamar("grabaciones", {})` debe traer la lista.
  - Quitar la tarea desde la ficha: desaparece de Pendientes en menos de 1 min.
  - iPhone: cerrar JLP por completo, volver a abrirlo, grabar 2 min, parar y ver la ficha.
- **Cuidado:**
  - Juntas y pláticas de terceros: transcripción y audio nunca en logs ni en `fede_orden`. El audio se borra al transcribir; solo queda texto.
  - En iPhone (PWA), la grabación puede cortarse si se bloquea la pantalla o la app sale a segundo plano. Por eso los tramos se suben cada 5 min: lo ya grabado no se pierde.
  - Una grabación de 90 min puede tardar varios minutos en Whisper. Se procesa en cola, no bloquea la laptop.
  - `raw\` de la bóveda es solo lectura según su CLAUDE.md. La transcripción nueva en `raw\juntas\` se crea (no se edita nada existente); confirmar con `bibliotecario`.
  - La hoja Tareas es de JLP; no borrar filas, solo cambiar estado por id.
  - Si la laptop está apagada, las grabaciones esperan en la cola.
  - No se manda ningún WhatsApp.

## Plan (orden propuesto)

1. **Hoy, rápido y de alto riesgo:** P1 (Cloudflare). Si se cae el dominio, se cae todo el app.
2. **Respuestas de Pato que destraban trabajo corto:** P3, P2, P4, P11 (login de Withings, ya hecho) y P12 (OK al simulacro del guardián). Juntas son unos 15 min míos.
3. **Ronda de pruebas en el iPhone.** Pato abre el app y manda capturas de lo que se vea mal. Eso va antes de agregar cosas nuevas.
4. **Para Claude, de más útil a menos:** C16 (quitar Fede de JLP; 10 min, pedido de Pato) → C1 → C13 (aviso de caídas en Pendientes; 10 min, solo laptop) → C17–C19 (guardián F1, hechos 9 dic) → C20 → C21 (con espejo Cloudflare) → C8 → C9 → C10 → C2 → C3 → C4 → C5 → C14 (animación del panel de Fede y de JLP; 10 min, solo laptop) → C15 (explicación de puntos en Tracker; 10 min) → C11 (preguntas y notas de voz; 45 min, toca server, Apps Script y laptop) → C12 (grabadora de juntas; 90 min, comparte el pipeline de C11, así que después de él) → C22 (Pendientes más claro, duplicados y «parece hecho»; 15+ min, toca server y WhatsApp) → C23 (título completo en 2 líneas, corrige C22; 5 min, solo `index.html`) → C24 (título corto generado si no cabe; 15+ min, toca server).
5. **Cuando Pato pueda:** P6 y P7.

## Tiempos (medidos con `tools/tiempos.py`)

- **Sesión del 16 al 19 de nov:** 79 mensajes y unas 4.1 h de trabajo activo, unos 3 min por mensaje.
- **Lo que más tardó:**
  - Calendario de Condotec: 9.3 min.
  - Fede con anillo y audio: 8.9 min.
  - Google Calendar en el app: 8.5 min.
  - Reiniciar el server: 8.1 min.
  - Regla de $500 diarios: 7.7 min.
  - Gestos del anillo: 7.2 min.
  - Confirmar depas: 7.1 min.
- **Lo que más frena no es el código, sino esperar algo de afuera:**
  - el ssh del server trabado (~1 h el 16 nov);
  - el permiso de Calendar (~25 min el 19 nov);
  - conectar la extensión de Chrome.

## Hecho (16 nov – 9 dic 2026)

**9 dic 2026 (guardián F1)**
- C17 guardián del server: esquema `guardia`, `guardian.py` cada 2 min, herramientas `latido`, `guardia_estado`, `guardia_salida_tomar`, `guardia_mantenimiento` (cd8e056 en servidor-casa; sync.mjs 7db6a2d en /opt/pato-whatsapp).
- C18 latidos desde la laptop: `vigilante.py` manda latidos, `latido.py` para tareas programadas (sin commit de JLP).
- C19 tarjeta Guardián en Inicio de JLP (81dc930, publicado en jlpog.app).
- Estado al publicar: 20 verdes, 1 rojo (tarea Windows Disponibilidad Condotec, error 0x8007010B, ya existía), 2 grises (CPAP apagada, Withings esperando su corrida).

**Inicio y general**
- Anillo de Fede arriba a la izquierda en todas las pestañas, siempre animado. Toque = micrófono on/off, doble toque = cancelar, «cancela» lo calla. Ya no hay pestaña Fede.
- Botón de colores fijo arriba a la derecha. Paleta por pestaña, con favoritos (estrella).
- Barra de pestañas reordenable (dejar picado). Deslizar a los lados cambia de pestaña, también sobre el tablero de Ideas.
- Las ventanas se cierran con ✕ o deslizando hacia abajo (también en Tracker y Finanzas).
- Sin zoom al escribir. Sin rebote blanco al jalar.
- Cabecera estándar en todas las pestañas: fecha chica y nombre de la hoja a 32 px.
- Gráficas de 7 días: pasos (de WHOOP), déficit de calorías y horas de sueño.
- Acentos neón: barrita en títulos, punto en la fecha, rayita en la pestaña activa, brillo en los puntos del calendario.
- Se quitó la pestaña Cámara. Pestaña **Ideas** con post-its de vidrio: mover, editar tamaño/color/capa, abrir en grande.

**Pendientes y calendario**
- Tareas con título y descripción. Fede les pone nivel.
- Grupos plegables: Vencidas, Hoy, Mañana, Próximas, Sin fecha y Hechas.
- Avance del día y avance general.
- Los pendientes de Condotec se marcan Hecho o se cambian texto y fecha. Los que vienen de WhatsApp se cierran en el server.
- Google Calendar sincronizado en los dos sentidos (permiso aprobado el 19 nov), con filtros Personal (verde), Tec (azul) y Condotec (gris).
- Tocar un evento lo edita: nombre, fecha, hora, lugar, notas, calendario y avisos. También lo borra.
- Entrega Evidencia 3 (27 nov) e inscripción de MR3001B (14 dic, avisos 2 días antes y el mismo día) en TEC.

**Condotec**
- Calendario del mes: entradas verdes, salidas rojas, pendientes azules y pagos amarillos. Va abajo de la lista de depas.
- En Atención, cada renglón se puede tocar para actualizar estatus o marcar Resuelto.
- En Edificio, los depas por confirmar preguntan «¿la info está bien?».

**Tracker**
- Proteína: 120 g o más = meta cumplida.
- Comida: meta de déficit de 300 kcal contra lo quemado según WHOOP.
- Pasos desde WHOOP.
- Mis comidas con macros reales: Sandwich fit 166, Ensalada 527, Atún con elote, Saladitas con contador [− 0 +] y Café con Lala Light +Proteína.
- La comida se escribe o se toma foto, y la IA la calcula y la guarda. Ya no hay cajas de kcal ni proteína.
- Suplementos en orden: Magnesio, Creatina, Zinc, Omega.
- Lo de WHOOP sale en tono oscuro y lo editable en claro.

**Finanzas**
- Los correos de BBVA se anotan solos cada 5 min (proyecto «Correos BBVA»).
- Saldos actualizados con las capturas.
- Regla de $500 diarios arrancando de cero; hoy solo cuenta el pádel de $120.
- Izzi $495 anotado, con su pago fijo el día 15.
- Se quitó el calendario semanal.

**Otros**
- 20 nov: WHOOP se copia cada 15 min (antes cada hora); Cam arranca sola con Windows; Cam en grande con zoom de pellizco y HD (1280 px) mientras está en grande.
- 20 nov: **Vigilancia en Cam**: la laptop detecta movimiento (OpenCV, `fede/camara.pyw`), Claude Haiku (`claude -p --model haiku`) dice si es persona, aviso por Web Push (`sw.js`, llaves en `fede/cam_vapid.json`, suscripciones en `/opt/pato-puente/cam.json`). Cajas naranja neón siguen lo que se mueve. Silenciar con rueda de horas/min. Máx. 1 aviso cada 2 min y 1 revisión de IA por minuto. Herramientas del puente: cam_vig, cam_evento, cam_aviso_foto, cam_sub_quitar.
- 20 nov: tocar una tarea en Pendientes abre su ficha con el texto completo y enlaces de dónde revisarlo (chat de WhatsApp, pedido y pagos de Amazon, Gmail, Cloudflare, BBVA, Canvas, pestaña del app…). Dejar picada sigue siendo la fecha.
- 20 nov: eventos del calendario en Pendientes salen en resumen (título 2 renglones, lugar sin URL, nota 2 renglones) y nunca se salen del ancho; tocar abre la ficha completa con links, Mapas, WhatsApp y botón Editar.
- 20 nov: editar y borrar eventos es instantáneo (jlp-ev-local): se ve al momento y Google Calendar se actualiza por detrás; borrar trae «Deshacer» 4 s; solo si falla avisa y regresa.
- 20 nov: Pendientes es una sola lista: tareas + pendientes de Condotec (hoja y WhatsApp), por fecha y nivel, con «Condotec · Loft X». Se quitó la sección «De Condotec». Palomear o editar los de Condotec es instantáneo (Fede/server por detrás).
- 20 nov: WhatsApp se revisa **cada hora** (cron de pato a la media, sync.mjs --rapida): pendientes nuevos, cambios de texto/fecha en los que ya están y resueltos a Hechas, directo en Pendientes de JLP. Sin mensajes nuevos no gasta a Claude.
- 20 nov: colores del calendario: cumpleaños rosa (o evento de todo el día que es solo un nombre), mensualidades 💳/cobros rojo, Tec/Ternium/Condotec y rutinas azul, cosas con Claude naranja, personal verde. Palomita en el calendario quita la tarea al instante.
- 20 nov: **pendientes con fecha → Google Calendar** («JLP Pendientes», eventos de todo el día con `jlp:<id>`): el puente (`ciclo_tareas_cal`, cada 20 s, solo si algo cambió) manda la lista a Apps Script (`evento` con accion `tareas`); palomear, cambiar fecha/texto o cerrar uno de Condotec se refleja en < 1 min. JLP no muestra ese calendario.
- 20 nov (b3ee461): **contratos firmados en la ficha del depa** (Condotec › Edificio): arrendatario, renta, depósito, inicio/fin, nota y «No cuadra» contra la hoja. Fuente: Obsidian «Contratos firmados Condotec» → `servidor-casa/puente/armar_contratos.py` → `contratos.json` (lo sube `subir_puente.sh`). Si cambia la nota: correr el script y subir el puente. La hoja de Adrián no se tocó.
- Suscripciones investigadas: unos $6,079 al mes en total (falta P2).
