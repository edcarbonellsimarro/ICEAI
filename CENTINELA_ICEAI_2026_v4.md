---
titulo: "CENTINELA+ Physical AI en el aula — Cuando el propio instituto se convierte en el mejor laboratorio"
evento: "ICEAI 2026 · Congreso Internacional de Inteligencia Artificial Educativa (Alicante)"
fuente: "CENTINELA_ICEAI_2026_v4.html (retocada por Edgar) — extracción por diapositiva"
version: "v4 de Edgar (03-12-2026, repo edcarbonellsimarro/ICEAI, commit 66ed1d5) + correcciones finales de JoseRa (enlaces, subtítulo, nota del guion)"
ponentes: "Edgar Carbonell (1-9) · José Ramón Cebolla (10-21)"
duracion: "20 min"
publicacion: "https://edcarbonellsimarro.github.io/ICEAI/ (QR de la portada → index.html → v4 y PDF)"
guion: "guion_JoseRa/ (un .md por diapositiva 10-20)"
---

# Presentación CENTINELA+ · ICEAI 2026 (v4) — contenido por diapositiva

> Equivalente legible del HTML interactivo: texto, gráficos, recursos y notas del ponente.
> Se omiten CSS, rutas SVG, el QR dibujado en SVG y el JavaScript. Los ficheros `media/` y `3d/` están en el repositorio.

## Estructura del relato (21 diapositivas)

| Bloque | Diapositivas | Ponente |
|---|---|---|
| El centro, la red, qué es y por qué | 1-5 | Edgar |
| Instalación: 3D, dispositivos, edificio conectado, plataforma | 6-9 | Edgar |
| Arquitectura: traza del dato, dos mundos | 10-11 | José Ramón |
| **Curso 2025-26** (reutilizable sin instalación): reto del dato, dos vías, casos, vídeos, kit | 12-16 | José Ramón |
| **Curso 2026-27**: formación MLOps (con la instalación operativa) | 17 | José Ramón |
| Propuesta 2026-27: CENTINELA 2.0 (edificio, conocimiento y datos) | 18-19 | José Ramón |
| Cierre y gracias (con contactos) | 20-21 | José Ramón |

## Cambios respecto a la v3

**Hechos por JoseRa (v4 = vJoserra):**

| Diapositiva | Cambio |
|---|---|
| 1 Portada | QR «Llévate la presentación» → edcarbonellsimarro.github.io/ICEAI |
| 10 Traza del dato | Etiquetas MQTT/Telegraf/InfluxDB con el esquema real de CAPTIA (Guía del alumnado v4) |
| 11 Dos mundos | Notas: puente hacia MLOps |
| 12-16 | Etiqueta «CURSO 2025-26» en el encabezado (los títulos no cambian) |
| 13 Dos vías | Vía A: enlace y QR a los datasets por caso (kit → casos-de-uso-reutilizables) |
| 15 Vídeos | Mosaico estático de la lista (8 miniaturas locales, enlazadas) |
| 17 Formación MLOps | Movida al inicio del bloque 2026-27; etiqueta «CURSO 2026-27» |
| Impresión | `@media print` sin animaciones (mapa y trazos visibles en el PDF) |
| index.html | Punto de entrada estable del QR |

**Retoques de Edgar sobre esa v4:**

| Diapositiva | Cambio |
|---|---|
| 1 Portada · pie · 21 Gracias | Subtítulo nuevo (en su versión, «Physical IA en el aula») |
| — | Eliminada «Un patrón que se repite» (34 aulas, patrón replicable, control local): 22 → 21 diapositivas |
| 10-20 | Ponente «JoseRa» → «José Ramón» en el encabezado |
| 21 Gracias | Fondo con la fachada del Simarro y correos de contacto de los dos ponentes |
| Toda | Reloj de presentación (abajo a la derecha; arranca al salir de la portada; T pausa/reanuda, 0 reinicia; oculto al imprimir) |

**Correcciones finales (JoseRa, 03-12-2026):**

| Diapositiva | Cambio |
|---|---|
| 1 · pie · 21 · `<title>` | «Physical IA en el aula» → «Physical AI en el aula» |
| 2 | La URL escrita `ieslluissimarro.org/projectes/excelencia` pasa a ser enlace |
| 15 | La URL escrita de la lista de YouTube pasa a ser enlace |
| 16 | La URL escrita del kit `github.com/JoseRamonProfesor/centinela-ies-simarro` pasa a ser enlace |
| 10 (notas) | Ruta del guion: `11_traza_del_dato.md` → `10_traza_del_dato.md` |

## Enlaces y QR

| Uso | URL | Diap. |
|---|---|---|
| Presentación (QR portada) | https://edcarbonellsimarro.github.io/ICEAI/ | 1 |
| Web del centro | https://ieslluissimarro.org/projectes/excelencia/ | 2 |
| Datasets públicos por caso | https://github.com/JoseRamonProfesor/centinela-ies-simarro/tree/main/casos-de-uso-reutilizables | 13 |
| Generador sintético | https://github.com/captia-technology/captia-synthetic-data-bms | 13 |
| Lista de vídeos | https://www.youtube.com/playlist?list=PLBpxYI9K1yOJ6ReU5TXAq5S0gi65KkYMo | 15 |
| Kit de reutilización | https://github.com/JoseRamonProfesor/centinela-ies-simarro | 16 |
| Contacto | e.carbonellmartine@edu.gva.es · jr.cebollacebolla@edu.gva.es | 21 |

---

## Diapositiva 1 — CENTINELA+ · Physical AI en el aula
**Texto en pantalla:**
- Cuando el propio instituto se convierte en el mejor laboratorio
- Qué hemos montado y cómo tu centro puede reutilizarlo
- Pilares: Sostenibilidad · Energía · IA · Educación
- Edgar Carbonell · José Ramón Cebolla
- IES Dr. Lluís Simarro · Xàtiva · Centro de Excelencia de FP en IA y Big Data
- ORGANISING:
- Llévate la presentación — PDF, versión interactiva y kit · edcarbonellsimarro.github.io/ICEAI
- https://iceai.myeducationcongress.org
**Recursos:** `media/iceai_logo.jpg`, `media/i_sost.png`, `media/i_energia.png`, `media/i_ia.png`, `media/i_edu.png`, `media/logo_simarro.png`, `media/organizadores.png`, `media/cefire.png`, `media/gva.png`, `media/qr_presentacion.png`
**Enlace:** https://edcarbonellsimarro.github.io/ICEAI/
**Notas del ponente:** Presentación. 20 minutos en total. Reparto en dos bloques: 1.ª parte, Edgar (diapositivas 1-9: el centro y la red de excelencia, introducción, el centro en 3D, instalación y plataforma) · 2.ª parte, José Ramón (10-21: arquitectura, curso 2025-26 —reto del dato, dos vías, casos, vídeos y kit—, curso 2026-27 —formación MLOps y CENTINELA 2.0— y cierre). Al empezar: «En la esquina tenéis un QR con la presentación, el PDF y el kit; no hace falta tomar notas».

---

## Diapositiva 2 — IES Dr. Lluís Simarro · Xàtiva
*Kicker / ponente:* EL CENTRO · EDGAR
**Texto en pantalla:**
- Centro de Excelencia de Formación Profesional
- Inteligencia Artificial y Big Data
- Red Estatal de Centros de Excelencia de FP · seleccionado en 2025
- Conoce el centro
- ieslluissimarro.org/projectes/excelencia
- IA Simarro
- Soberanía del dato
- AI Secure Campus
- Ciberseguridad del campus con IA
- CENTINELA+
- Edificio inteligente como laboratorio vivo
**Recursos:** `media/logo_simarro.png`, `media/i_ia.png`, `media/i_robusto.png`, `media/i_edificio.png`
**Enlace:** https://ieslluissimarro.org/projectes/excelencia/
**Notas del ponente:** Quiénes somos: el IES Dr. Lluís Simarro de Xàtiva, Centro de Excelencia de FP en Inteligencia Artificial y Big Data, dentro de la Red Estatal de Centros de Excelencia (seleccionado en 2025). Los tres proyectos del PP3: IA Simarro, AI Secure Campus y CENTINELA+. Hoy hablamos de CENTINELA+. El QR lleva a la web del centro.

---

## Diapositiva 3 — Cuatro centros de excelencia, un proyecto común
*Kicker / ponente:* UNA RED, UN PROYECTO · EDGAR
**Texto en pantalla:**
- 4 centros de excelencia de FP en IA y Big Data en España
- CENTINELA es el eje común que comparten los cuatro centros.
**Gráfico SVG** (Mapa de España con los cuatro centros de excelencia de FP en IA y Big Data unidos por CENTINELA): PORTUGAL · FRANCIA · IES Dr. Lluís Simarro · Xàtiva · Comunitat Valenciana · CIFP Carlos III · Cartagena · Región de Murcia · IES Ribera del Tajo · Talavera de la Reina · Castilla-La Mancha · Centro de Formación Somorrostro · Muskiz · País Vasco · CENTINELA · proyecto común
**Notas del ponente:** En España hay cuatro centros de excelencia de FP en IA y Big Data: Xàtiva, Cartagena, Talavera de la Reina y Muskiz. Se encienden uno a uno y las guías punteadas convergen en CENTINELA: el proyecto que se ha tomado como eje común de los cuatro centros.

---

## Diapositiva 4 — Qué significa CENTINELA
*Kicker / ponente:* INTRODUCCIÓN · EDGAR
**Texto en pantalla:**
- CENTINELA+
- Centro Educativo NeTwork INteligente para el Entrenamiento, La investigación y el Aprendizaje
- La idea en una frase
- Convertir el propio edificio del instituto en un edificio inteligente sostenible que se monitoriza y optimiza con IA, y que a la vez es el laboratorio real donde aprende el alumnado.
**Recursos:** `media/i_edificio.png`
**Notas del ponente:** Qué es CENTINELA+. Acrónimo y la idea en una frase: el edificio como problema real y como laboratorio.

---

## Diapositiva 5 — Un problema real, no inventado
*Kicker / ponente:* EL PORQUÉ · EDGAR
**Texto en pantalla:**
- “¿Por qué enseñar con problemas inventados cuando a nuestro alrededor tenemos problemas reales sin resolver?”
- El centro consume energía a diario sin saber cómo, cuándo ni dónde.
- Las decisiones de climatización se toman a mano: sin ocupación ni previsión.
- Ese consumo se puede optimizar de forma significativa con la tecnología adecuada.
- Eficiencia energética y formación: objetivos equivalentes. El edificio es el problema real… y ese problema es el aula.
**Recursos:** `media/i_e7.png`, `media/i_e8.png`, `media/i_energia.png`
**Notas del ponente:** Partimos de un problema real del centro: consumo sin medir y climatización a mano.

---

## Diapositiva 6 — El centro en 3D: un edificio que se mide
*Kicker / ponente:* EL CENTRO EN 3D · EDGAR
**Texto en pantalla:**
- IES Dr. Lluís Simarro · vista general
- Botones: ⏯ Reproducir / pausar · Explorar en 3D (interactivo)
- Aviso: Prototipo · datos simulados con las variables de CENTINELA+
**Vídeo:** `media/centro3d_edificio.mp4`, `media/centro3d_edificio.webm` (póster `media/poster_edificio.jpg`)
**Visor 3D:** `3d/edificio.html`
**Notas del ponente:** Recorrido 3D del IES Simarro (≈25 s). Cada aula sensorizada es una zona del edificio: verde = bien, rojo = atención. A las 11:00 el recreo vacía las aulas. Para enseñar el aula por dentro: botón «Explorar en 3D» (interactivo), clic en un aula y «Entrar en el aula». Botón «Volver a la presentación» para salir. Aclarar: prototipo con datos simulados con las variables de CENTINELA+; volúmenes aproximados.

---

## Diapositiva 7 — Instalación CENTINELA: qué se ha montado
*Kicker / ponente:* INSTALACIÓN · EDGAR
**Texto en pantalla:**
- POR AULA
- Multisensor: ocupación, CO₂, temperatura, humedad, ruido y luminosidad, en continuo. Medición eléctrica de cada aula.
- Actuadores sobre iluminación y climatización.
- Pasarela de comunicación: alimentación por planta y gateway de integración, con publicación de datos a la red.
- Ver los dispositivos del aula en 3D
- Fotos: Multisensor · Actuador 4×16 A · Electroválvula · Pasarela MH201 · Servidor MyHome · Fuente E56
**Recursos:** `media/i_multi.png`, `media/i_act.png`, `media/i_energia.png`, `media/d_multisensor.jpg`, `media/d_bmsw.jpg`, `media/d_valvula.jpg`, `media/d_mh201.jpg`, `media/d_hs.jpg`, `media/d_e56.jpg`
**Visor 3D:** `3d/aula-dispositivos.html`
**Notas del ponente:** Qué hay en cada aula: multisensor, actuadores y pasarela por planta. Botón «Dispositivos en 3D» para mostrarlos sobre el aula.

---

## Diapositiva 8 — Edificio conectado
*Kicker / ponente:* INSTALACIÓN · EDGAR
**Texto en pantalla:**
- 34 aulas · 4 líneas · 3 plantas — cada línea es un bus con su cabecera
- Cabecera: E56 + F460 + MH201 — alimenta, gestiona y publica por IP
- En gris: aulas pendientes — candidatas a la ampliación (fase 2)
**Gráfico SVG** (Esquema de las 34 aulas conectadas en 4 líneas de bus): Planta 2 · E · S · Planta 1 · E · S · Planta 0 · E · S · Red IP · del centro · MQTT · Plataforma · captia.ai · datos · paneles · control · Alumnado · modelos de IA · Línea 1 · Línea 2 · Línea 3 · Línea 4 · Pendiente (fase 2) · Cabecera
  - Tooltips: 64 elementos (p.ej. P2E01, P2E02, P2E03, P2E04…)
**Notas del ponente:** Esquema real de la instalación: 34 aulas en 4 líneas de bus y 3 plantas. Cada línea tiene su cabecera (E56 alimenta el bus, F460 gestiona la línea, MH201 publica los datos por IP). Los puntos que viajan son los datos llegando por MQTT a la plataforma, y de ahí al alumnado. En gris, las aulas pendientes: candidatas a la fase 2.

---

## Diapositiva 9 — Plataforma web CENTINELA
*Kicker / ponente:* PLATAFORMA WEB · EDGAR
**Texto en pantalla:**
- Donde el centro vive el dato día a día: captia.ai
- Paneles en tiempo real — confort, aire, consumo
- Alarmas — confort o energía
- Automatizaciones y consignas — controladas y registradas
**Recursos:** `media/i_paneles.png`, `media/i_alarma.png`, `media/i_act.png`
**Vídeo:** `media/Plataforma.mp4`, `media/Plataforma.webm` (póster `media/poster_plataforma.jpg`)
**Notas del ponente:** Donde el centro vive el dato: paneles por aula, alarmas y automatizaciones registradas. Vídeo de 1 min: SCADA de la planta, detalle de un aula, dashboards, automatizaciones y variables (sin sonido). Fin de la 1.ª parte: paso a José Ramón (la traza del dato).

---

## Diapositiva 10 — La traza del dato: del aula a la pantalla
*Kicker / ponente:* ARQUITECTURA · 1/2 · José Ramón
**Texto en pantalla:**
- 1 Sensor del aula (mide en continuo) › 2 MQTT (envía cada medida) › 3 Telegraf (recoge y captura) › 4 InfluxDB (histórico de datos) › 5 Plataforma (captia.ai / Grafana)
- Qué se mide: Ocupación · CO₂ · Temperatura · Humedad · Ruido · Luminosidad · Consumo eléctrico
- MQTT: `captia/…/AULA01/telemetry/co2` · `{"value": 712}` · un mensaje por medida · QoS 1
- Telegraf: `mqtt_consumer` · topic → 5 etiquetas · continua o cambio de estado · `outputs.influxdb_v2`
- InfluxDB: `captia_point` · tags: centro, aula, variable · field: `value` · raw → 1 min → 15 min → 1 h
- Plataforma: paneles por aula · histórico y tendencias · alertas CO₂ > 1000 · exportar CSV · datasets para IA
- Una cadena estándar y ordenada y, precisamente por estar estandarizada, reproducible en cualquier centro.
**Recursos:** `media/i_sensor.png`, `media/i_mqtt.png`, `media/i_telegraf.png`, `media/i_db.png`, `media/i_plat.png`
**Notas del ponente:** Recorrido del dato en cinco pasos estándar. Fila de etiquetas: la primera es lo que mide el aula; la última, lo que obtiene el centro; las tres centrales son el detalle técnico real (esquema de CAPTIA, el mismo que usa el kit). No leerlas: señalar el topic y decir «el propio nombre del mensaje ya dice de qué aula y qué variable es». Guion detallado: guion_JoseRa/10_traza_del_dato.md

---

## Diapositiva 11 — Dos mundos conectados
*Kicker / ponente:* ARQUITECTURA · 2/2 · José Ramón
**Texto en pantalla:**
- Mundo del edificio y CAPTIA
- Sensores → datos → plataforma CAPTIA de operación del centro.
- canal controlado
- Mundo educativo
- El alumnado trabaja con esos datos para entrenar modelos.
- Solo los modelos aprobados influyen en la operación → experimentar con responsabilidad real, sin riesgo para el centro.
**Recursos:** `media/i_edificio.png`, `media/i_canal.png`, `media/i_edu.png`, `media/arquitectura.png`
**Notas del ponente:** Dos mundos separados por un canal controlado. En azul, el edificio y CAPTIA (producción); en verde, el mundo educativo (datasets, Codabench, MLOps). Solo los modelos aprobados influyen en la operación del centro. Puente: «Ese canal controlado es justo lo que estrenamos este curso con la formación MLOps; antes, os cuento cómo arrancamos el curso pasado, cuando aún no había datos».

---

## Diapositiva 12 — El reto del dato: el punto de partida
*Kicker / ponente:* CURSO 2025-26 · EL RETO DEL DATO · José Ramón
**Texto en pantalla:**
- Los sensores acaban de instalarse
- Los modelos necesitan meses de historia para aprender
- ¿Cómo trabaja el alumnado desde el primer día? Con dos vías complementarias y equivalentes.
**Recursos:** `media/i_reloj.png`, `media/i_sens2.png`, `media/i_hist.png`
**Notas del ponente:** Curso 2025-26. Los modelos necesitan historia; los sensores acaban de llegar. ¿Cómo empezar el primer día?

---

## Diapositiva 13 — Dos vías complementarias
*Kicker / ponente:* CURSO 2025-26 · EL RETO DEL DATO · José Ramón
**Texto en pantalla:**
- Vía A · Datasets públicos
- Conjuntos de datos reales de otros edificios y aulas, con variables parecidas a las de CENTINELA. Permiten entrenar y validar modelos ya. Qué dataset usa cada caso: github.com/JoseRamonProfesor/centinela-ies-simarro → casos-de-uso-reutilizables
- Vía B · Generador sintético
- Imita el funcionamiento real del edificio y reproduce el mismo recorrido del dato. Repositorio público en GitHub: github.com/captia-technology/captia-synthetic-data-bms
- Las dos permiten arrancar sin esperar, y lo construido sirve luego con los datos reales del edificio.
**Recursos:** `media/i_dataset.png`, `media/qr_datasets.png`, `media/i_sintetico.png`, `media/qr_sintetico.png`
**Enlace:** https://github.com/JoseRamonProfesor/centinela-ies-simarro/tree/main/casos-de-uso-reutilizables
**Enlace:** https://github.com/captia-technology/captia-synthetic-data-bms
**Notas del ponente:** Curso 2025-26. Vía A, datasets públicos (BDG2, UCI, LBNL FDD, ERA5…; el detalle por caso está en el kit, carpeta casos-de-uso-reutilizables); vía B, generador sintético de CAPTIA (público en GitHub).

---

## Diapositiva 14 — Casos de uso con tu alumnado
*Kicker / ponente:* CURSO 2025-26 · KIT REPLICABLE · 1/3 · José Ramón
**Texto en pantalla:**
- Predicción de consumo — eléctrico a 24 h
- Calidad de aire — confort y ocupación
- Anomalías — en climatización
- Meteorología — y generación solar
- Asistente conversacional — del edificio
- Avanzado — soporte, gran escala, visión
- Todos abordables por cualquiera de las dos vías y diseñados para reutilizarse con los datos reales.
**Recursos:** `media/i_energia.png`, `media/i_multi.png`, `media/i_anom.png`, `media/i_meteo.png`, `media/i_chat.png`, `media/i_avanz.png`
**Notas del ponente:** Seis casos de uso que el alumnado puede abordar por cualquiera de las dos vías.

---

## Diapositiva 15 — Los vídeos del alumnado
*Kicker / ponente:* CURSO 2025-26 · KIT REPLICABLE · 2/3 · José Ramón
**Texto en pantalla:**
- Cada equipo defiende su proyecto con un vídeo divulgativo para público no técnico.
- Lista de reproducción completa
- Proyectos presentados por el alumnado del curso 2025-2026
- Lista de YouTube
- youtube.com/playlist?list=PLBpxYI9K1yOJ6ReU5TXAq5S0gi65KkYMo
- IES Simarro · Especialización IA & Big Data — Trabajos del alumnado · 8 vídeos
- A Pipeline IoT del edificio B Predicción del consumo C Diagnóstico predictivo E Generación solar y consumo H Chatbot + RAG + agentes I Spark vs. pandas J Tráfico con visión artificial F·D·QA MLOps, aire y QA con agentes
**Recursos:** `media/i_yt.png`, `media/qr_playlist.png`, `media/i_yt.png`, `media/yt/bzYorMz1oQs.jpg`, `media/yt/isyXMVXwPLU.jpg`, `media/yt/eJwcpEyGr3Y.jpg`, `media/yt/_a9JRYMn-iQ.jpg`, `media/yt/T3azAEGzXfo.jpg`, `media/yt/OjgXd9dRkXg.jpg`, `media/yt/YydVsHhgbZ4.jpg`, `media/yt/hkjsNaMlWDA.jpg`
**Enlace:** https://www.youtube.com/playlist?list=PLBpxYI9K1yOJ6ReU5TXAq5S0gi65KkYMo
**Enlace:** https://youtu.be/bzYorMz1oQs
**Enlace:** https://youtu.be/isyXMVXwPLU
**Enlace:** https://youtu.be/eJwcpEyGr3Y
**Enlace:** https://youtu.be/_a9JRYMn-iQ
**Enlace:** https://youtu.be/T3azAEGzXfo
**Enlace:** https://youtu.be/OjgXd9dRkXg
**Enlace:** https://youtu.be/YydVsHhgbZ4
**Enlace:** https://youtu.be/hkjsNaMlWDA
**Notas del ponente:** Curso 2025-26. Cada equipo defiende su proyecto con un vídeo divulgativo. A la derecha, la lista completa (no se reproduce ningún vídeo). Si hay que destacar uno: el H, el asistente que en la defensa llamó en directo al modelo de otro equipo. QR a la lista.

---

## Diapositiva 16 — Llévatelo a tu centro
*Kicker / ponente:* CURSO 2025-26 · KIT REPLICABLE · 3/3 · José Ramón
**Texto en pantalla:**
- Enunciados del proyecto — y guías para el alumnado
- Arquitectura de referencia — y guía de organización de datos
- Stack 100 % open source — mismas herramientas, sin licencias
- Generador sintético — como punto de partida
- Todo en un único enlace: Kit de reutilización CENTINELA en GitHub
- github.com/JoseRamonProfesor/centinela-ies-simarro
**Recursos:** `media/i_doc.png`, `media/i_arq.png`, `media/i_oss.png`, `media/i_sintetico.png`, `media/qr_kit.png`
**Enlace:** https://github.com/JoseRamonProfesor/centinela-ies-simarro
**Notas del ponente:** Todo lo necesario para replicarlo, en un único enlace.

---

## Diapositiva 17 — Formación MLOps: del dato real al aula
*Kicker / ponente:* CURSO 2026-27 · FORMACIÓN MLOPS · José Ramón
**Texto en pantalla:**
- Datos reales — el alumnado exporta datasets del propio edificio
- Compite y aprende — reto en Codabench con ranking de modelos
- Su IA, en el aula — los mejores se publican y el aula pasa a modo IA, supervisada
**Gráfico SVG** (Ciclo MLOps: datos reales del aula, dataset, reto en Codabench, mejores modelos, publicación en la plataforma y aula en modo IA): M1 · M2 · M3 · M4 · M5 · M6 · modelos del alumnado · 1 · Aula real · sensores del edificio · 2 · Dataset real · aulas, variables y periodo · 3 · Reto en Codabench · el alumnado entrena · 4 · Los mejores · ranking de modelos · 5 · Publicación · contenedor en la plataforma · IA · 6 · Aula en modo IA · el modelo decide, supervisado · Ciclo MLOps · con datos reales del edificio
**Notas del ponente:** La formación MLOps: el alumnado toma datasets reales del edificio desde la plataforma (aulas, variables y periodo), compite en un reto de Codabench con ranking y entrega su modelo (función de predicción y pesos). El profesorado publica los mejores en la plataforma como contenedor; una automatización de CAPTIA los conecta y el aula pasa a modo IA, siempre supervisada. Así se comprueba en el aula real cómo funciona la plataforma con la IA del alumnado. Curso 2026-27: es lo que ya se puede hacer porque la instalación está completa y funciona.

---

## Diapositiva 18 — CENTINELA 2.0: lo que viene · el edificio
*Kicker / ponente:* CENTINELA 2.0 · 1/2 · José Ramón
**Texto en pantalla:**
- Curso 2026-27 · propuesta en preparación
- Monitorización inalámbrica
- Consumo de las aulas actuales y de los espacios singulares: cafetería, cocina, gimnasio…
- Aula prototipo y formativa
- Ambiente, ocupación e iluminación con temperatura de color regulable (DALI-2) para favorecer la concentración.
- Energía y clima
- Producción fotovoltaica y estación meteorológica del centro, integradas en la plataforma.
**Gráfico SVG** (Ilustración: edificio con medidores inalámbricos, aula prototipo con iluminación regulable, placas fotovoltaicas y estación meteorológica): Fotovoltaica · Estación · meteorológica · Aula prototipo y formativa · cálida · fría · DALI-2 · Cafetería · Cocina · Gimnasio · Espacios singulares · Red inalámbrica común · medidores de consumo
**Recursos:** `media/i_sensor.png`, `media/i_edu.png`, `media/i_meteo.png`
**Notas del ponente:** Lo que viene: convocatoria 2026-27, propuesta en preparación (el despliegue se extendería hasta 2027). Primera mitad: el edificio. Medición inalámbrica de aulas actuales y espacios singulares; aula prototipo y formativa con temperatura de color regulable (DALI-2), porque hay estudios que relacionan esa temperatura con la concentración; e integración de la fotovoltaica y la estación meteorológica.

---

## Diapositiva 19 — CENTINELA 2.0: lo que viene · conocimiento y datos
*Kicker / ponente:* CENTINELA 2.0 · 2/2 · José Ramón
**Texto en pantalla:**
- Asesoramiento energético
- Diagnóstico de una empresa externa especializada… que después se convierte en formación para el alumnado.
- Facturación con IA
- Un módulo que analiza las facturas energéticas y las cruza con el consumo medido.
- Dispositivos MQTT abiertos
- El alumnado conecta sus propios dispositivos a la plataforma: leer, analizar, hacer estadística.
- Transferencia
- El modelo de ampliación, compartido con los centros de la línea CENTINELA.
**Gráfico SVG** (Ilustración: la plataforma conecta el asesoramiento energético externo, las facturas analizadas con IA, los dispositivos MQTT del alumnado y otros centros): diagnóstico · transfiere el · conocimiento · análisis con IA · lectura · estadística · datos reales · modelo replicable · Plataforma · CENTINELA 2.0 · captia.ai · Asesoramiento energético · empresa externa especializada · diagnóstico y recomendaciones · Facturas · energéticas · + consumo medido · Alumnado · formación, · modelos de IA · Dispositivos · MQTT del alumnado · formación e investigación · Otros centros · línea CENTINELA
**Recursos:** `media/i_colab.png`, `media/i_doc.png`, `media/i_mqtt.png`, `media/i_red.png`
**Notas del ponente:** Segunda mitad: conocimiento y datos. Lo más relevante: el asesoramiento energético de una empresa externa especializada; su diagnóstico no se queda en un informe, se convierte en formación para el alumnado. Además, un módulo de IA que analiza las facturas, una funcionalidad para que el alumnado conecte sus propios dispositivos MQTT (formación e investigación) y la transferencia del modelo a los centros de la línea CENTINELA.

---

## Diapositiva 20 — Cierre y colaboración
*Kicker / ponente:* CIERRE · José Ramón
**Texto en pantalla:**
- −15 % reducción de consumo en aulas piloto
- objetivo del proyecto
- Un proyecto en marcha y una red que crece.
- ¿Quieres replicarlo o colaborar en innovación futura? Hablemos.
**Recursos:** `media/i_red.png`, `media/i_colab.png`
**Notas del ponente:** Cierre: objetivo del −15 % y llamada a colaborar.

---

## Diapositiva 21 — Thank you / Gracias / Gràcies!
**Texto en pantalla:**
- CENTINELA+ Physical AI en el aula · IES Dr. Lluís Simarro · Xàtiva
- Edgar Carbonell · e.carbonellmartine@edu.gva.es
- José Ramón Cebolla · jr.cebollacebolla@edu.gva.es
**Recursos:** `media/iceai_logo.jpg`, `media/logo_simarro.png`
**Notas del ponente:** Gracias. Turno de preguntas.

---
