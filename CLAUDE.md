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

### Probar en el iPhone (hecho, pero Pato no lo ha confirmado)
- Comida por texto y por foto (Fede calcula y guarda).
- Anillo de Fede: un toque para micrófono on/off, doble toque cancela, «cancela» lo calla.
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
2. **Respuestas de Pato que destraban trabajo corto:** P3, P2, P4 y P11 (login de Withings). Juntas son unos 15 min míos.
3. **Ronda de pruebas en el iPhone.** Pato abre el app y manda capturas de lo que se vea mal. Eso va antes de agregar cosas nuevas.
4. **Para Claude, de más útil a menos:** C1 → C8 → C9 → C10 → C2 → C3 → C4 → C5 → C11 (preguntas y notas de voz; 45 min, toca server, Apps Script y laptop) → C12 (grabadora de juntas; 90 min, comparte el pipeline de C11, así que después de él).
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

## Hecho (16–19 nov 2026)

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
