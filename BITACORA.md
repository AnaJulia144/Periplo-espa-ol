# Bitácora de Anita

> Aquí se anota **en qué va cada proyecto** y **dónde nos quedamos**.
> Al final de cada sesión, Claude actualiza el proyecto en el que trabajamos
> y agrega una línea en el *Registro de sesiones* (abajo).
> Al empezar una sesión, Claude lee esto primero.
> Cuando sea buen momento para cortar, Claude guarda aquí el avance y le sugiere a Anita seguir en un chat nuevo (ver CLAUDE.md, sección 7).

---

## Los 5 proyectos

| # | Proyecto | Estado | Última vez |
|---|----------|--------|------------|
| 1 | Plan de estudios oficial | 84 semanas en 21 meses (A1 1–20 · A2 21–36 · B1 37–48 · B2 49–60 · C1 61–72 · C2 73–84). Kit de bienvenida con explicación y presentaciones. Falta reinventar de la 21 en adelante | 2026-11-21 |
| 2 | Hub de la maestra y portal del alumno | Hub publicado en Vercel, con pestañas Plan, Gramática y Práctica, kit y motor de presentaciones. Falta el portal de David | 2026-11-21 |
| 3 | Código de los juegos (los "motores") | UNO en línea (falta repetir la prueba en iPhone) y Flashcards migrado | 2026-11-21 |
| 4 | Versiones de los juegos (bibliotecas de contenido) | 1 versión del UNO (semana 19). Flashcards lee las palabras directo del plan | 2026-11-21 |
| 5 | Seguimiento de David | Va en la semana 20, modo experimental. Sin notas todavía | 2026-11-16 |

---

## 1. Plan de estudios oficial

**Qué es:** el curso de Anita, de cero, para adultos angloparlantes que viajan por trabajo y turismo. Vive en `datos/curso.js`.

**Dónde me quedé (2026-11-21):**
- **84 semanas = 21 meses de 4 semanas.** A1 = 1–20, A2 = 21–36, B1 = 37–48, B2 = 49–60, C1 = 61–72, C2 = 73–84.
- Semanas 1–20 con vocabulario y traducción al inglés. De la 21 en adelante, **borrador** con 2 gramáticas relacionadas e ideas de título.
- Lo que había que debatir con el Cervantes **ya se resolvió**: semana 18 nueva de *gustar / encantar*, cortesía (*me gustaría / ¿podría…?*), *poder* en la semana 12, comparativos e imperativo en el A2, interrogativos semana a semana. El indefinido se queda antes que el perfecto.
- Libros de ACLingua 2–4 analizados y aplicados al reacomodo por meses (4 semanas nuevas y temas de México). **Libro 1 pendiente** (no se pudo leer).
- **Kit de bienvenida:** parte 1 «¿Cómo se deletrea?» (pronunciación, 15 diapositivas) y parte 2 «Hola. Soy…» (ser, 5 diapositivas). Con pestaña Práctica (flashcards).

**Nuevo (2026-11-28): el plan se va a meter en el molde de la cinta de Israel** (nivel = cinta de semanas · semana = ciudad · casilla = juego + banco · vocabulario cerrado · escalera de 5 peldaños). Ver CLAUDE.md, decisión del 2026-11-28. Copia del repo de Israel, solo para consultar: `Documents\GitHub\proyecto-periplo`.

**Siguiente paso:** **1)** Las horas: cuántas horas reales por semana tiene el alumno (clase + práctica) y cuántas pide el A1 → eso dice cuántas semanas caben en el A1 y qué se va a la vuelta 2. **2)** Elegir la ruta de ciudades (propuesta: México). **3)** Meter la semana 1 en el molde como prueba (parte 1 = core, parte 2 = contraste, + reto; ~30 palabras; casillas por peldaño). Pendiente aparte: que Anita revise las presentaciones del kit.

**Pendientes:**
- [ ] Revisar las presentaciones del kit (Anita).
- [ ] Semana 18 sin lista de palabras.
- [ ] Revisar las traducciones (Anita).
- [ ] "Lechuga" está en dos listas de la semana 15: decidir dónde se queda.
- [ ] Notas viejas de Anita: apariencias parte 2, "me siento incómoda", "me da vergüenza / pena", "desde / hasta".
- [ ] Leer el libro 1 (foto del índice o lector de PDF).
- [ ] Reinventar semanas 21 en adelante.

**Regla desde ahora:** toda palabra nueva entra con su traducción (`palabra = translation`).

---

## 2. Hub de la maestra y portal del alumno

**Qué es:** el sitio. El hub es el "stock" de Anita: ahí se guardan, organizan, publican y comparten las versiones de los juegos. El portal es donde los alumnos encuentran sus juegos.

**Dónde me quedé (2026-11-21):**
- Hub publicado en https://periplo-espa-ol.vercel.app (panel en `/panel/`). Se actualiza solo con cada subida a GitHub.
- Cada semana tiene pestañas: Contenido · Plan · Gramática · Práctica · Evaluación · Publicar. «Plan de estudios» abre el cuadro de todo el curso.
- Kit de bienvenida en el panel (`#/kit`).
- **Motor de presentaciones** (`presentacion/`): en la pestaña Gramática, botones «Ver presentación» y «Copiar link».
- Las versiones de los juegos se ven en Semana → Práctica (Abrir / Copiar link).

**Siguiente paso:** proponer el portal de David (código + nombre).

**Pendientes:**
- [ ] Portal de David (código + nombre).
- [x] Publicado en Vercel (2026-11-16).
- [x] Firebase creado y conectado (2026-11-16).
- [x] El repo de GitHub se queda **público** (Vercel gratis lo necesita). Regla: nunca contraseñas ni llaves de IA en el repo.

---

## 3. Código de los juegos (los "motores")

**Qué es:** programar cada juego **una sola vez**, sin palabras metidas adentro. El juego lee su contenido de una biblioteca.

**Los 5 juegos:** UNO · Match · Serpientes y escaleras · Completar oraciones · Flashcards.

| Juego | Estado |
|-------|--------|
| UNO | ✅ Funcionando en línea (`juegos/uno/`). Arreglos de iPhone hechos; falta confirmarlos en otra partida |
| Flashcards | ✅ Migrado (`juegos/flashcards/`), conectado a las palabras del kit y de cualquier semana |
| Match | Falta el código de Gemini |
| Serpientes y escaleras | Falta el código de Gemini |
| Completar oraciones | Falta el código de Gemini |

**UNO (2026-11-16):** motor de "cartas por grupo", salas en línea con Firebase. Primera partida con Israel en iPhone → arreglos: aviso «¡Es tu turno!», conexión segura en iPhone, refresco cada 8 s, recargar ya no saca de la sala.

**Flashcards (2026-11-21):** misma mecánica de Gemini (voltear, I learned / I didn't learn, minijuego cada 5 aprendidas, repaso) con los colores de Anita. Lee las palabras de `datos/curso.js`: si cambia una palabra en el plan, cambia en el juego.

**Siguiente paso:** otra partida de UNO para confirmar los arreglos en iPhone; que Anita pruebe Flashcards; elegir el tercer juego y pedir su código de Gemini.

---

## 4. Versiones de los juegos (bibliotecas)

**Qué es:** cada versión = un motor + una biblioteca de contenido (palabras, preguntas u oraciones).
Ejemplo: "UNO – Semana 19 – Verbos en pasado". Se publica en el portal o se manda el link por WhatsApp.

**Cómo lo hacía antes:** creaba el UNO en Gemini, copiaba el código a otro chat y lo rehacía con otro vocabulario. Cada versión era una copia entera del juego.

**Dónde me quedé (2026-11-21):**
- Las versiones viven en `datos/versiones.js`. La primera: `uno-s19-preterito` (conserva su nombre aunque David ya está en la semana 20, para no romper links).
- **Respuesta a una pregunta abierta:** sí, un juego puede tomar las palabras de una semana del plan automáticamente. Flashcards ya lo hace (`?kit=1` o `?semana=N`).

**Siguiente paso:** decidir si las versiones se siguen guardando en `datos/versiones.js` o pasan a Firebase con un editor en el panel.

**Preguntas abiertas:**
- ¿Las versiones viejas que ya están en Gemini se pasan o se rehacen?

---

## 5. Seguimiento de David

**Qué es:** lo que Anita ya hace con David (modo experimental). Lo que funcione con él se pasa al plan oficial.

**Dónde me quedé:** David va en la **semana 20** (pretérito indefinido, verbos regulares). Antes era la 19; cambió el número porque se agregó la semana de *gustar*.

**Siguiente paso:** anotar aquí qué se probó con David cada semana y qué se cambiaría en el curso oficial.

**Observaciones de las clases con David:** _(se irán llenando)_

---

## Registro de sesiones

- **2026-11-15** · (1, 2) Arranque: entrevista, estilo, nombre, cómo entra David.
- **2026-11-16** · (2) Esqueleto del hub en localhost, una sola carpeta del proyecto.
- **2026-11-16** · (1) Semanas 1–19 a `datos/curso.js`, comparación con el Cervantes, traducciones al inglés de las 1,101 palabras. Se creó esta bitácora con los 5 proyectos.
- **2026-11-16** · (2, 3) Vercel conectado y primer deploy confirmado. Recibido y revisado el UNO de conjugación.
- **2026-11-16** · (2, 3) Una sola carpeta local (la vieja a la Papelera). Motor del UNO construido con colores cálidos y conectado al panel. Pendiente: crear Firebase.
- **2026-11-16** · (3) Firebase creado y conectado; el UNO funciona en línea y está publicado.
- **2026-11-16** · (3) Primera partida con Israel → 3 arreglos al UNO (turno visible, iPhone, recargar).
- **2026-11-16** · (1) Debate con el Cervantes: se queda el orden de los pasados; semana nueva de *gustar* entre la 17 y la 18 (por aplicar); Anita explicó su fórmula de 6 pasos para la gramática.
- **2026-11-16** · (1) Curso reacomodado: semana 18 nueva (gustar), niveles A1–B2, movimientos al A2, ordinales (sem. 5) y «algo más / nada más» (sem. 6). David pasa a la semana 20.
- **2026-11-16** · (1) 2.º ajuste: imperativo al A2 (31), cortesía en la 34, parecer/llevar en la 36, *poder* en la 12.
- **2026-11-16** · (1) Semana 35 completa (objeto indirecto repetido) y semana 45 completa (deberías / podrías / tendrías que).
- **2026-11-16** · (1) Partes 2 completas: 21 (conectores de narración), 40 (donde / lo que separados), 55 y 56 (tiempos compuestos separados). Semana 27 ordenada (contraste indefinido vs. imperfecto + conectores avanzados; cuerpo y médico como vocabulario).
- **2026-11-17** · (2) Panel: pestañas Plan y Gramática en cada semana; cuadro de todo el curso en «Plan de estudios».
- **2026-11-17** · (1, 2) 3 ideas de título por parte en las 56 semanas (pestaña Plan). Carpeta privada `libros/` para los PDF de Anita.
- **2026-11-18** · (1) Anita explicó su dinámica de ciclos de 4 semanas (entrada en cualquier semana, corte mensual, repaso acumulado). Sus 4 libros «Aprender a enseñar español» ya están en `libros/`.
- **2026-11-19** · (1) Análisis de los libros 2–4 contra el plan: gramáticas que faltan + temas de México/turismo. Libro 1 pendiente (no se pudo leer).
- **2026-11-19** · (1, 2) Curso a 60 semanas en 15 meses con lo de los libros (4 semanas nuevas) y kit de bienvenida en el panel.
- **2026-11-19** · (1) Niveles C1 y C2: 24 semanas nuevas (84 en total, 21 meses).
- **2026-11-19** · (1) «Se» de los accidentes en la semana 37.
- **2026-11-20** · (1) Revisión del kit: pronunciación (parte 1) + ser (parte 2), con las frases de la semana 1. Siguiente: material de pronunciación de Anita y luego la semana 1.
- **2026-11-21** · (1, 2) Diapositivas del kit (15 + 5) con la portada como n.º 1 y motor de presentaciones funcionando. Siguiente: que Anita revise las presentaciones del kit; luego la semana 1.
- **2026-11-21** · (2, 3) Pestaña Práctica en el kit, lista para el juego de flashcards (falta el código de Gemini).
- **2026-11-21** · (3) Flashcards migrado de Gemini y conectado al kit (países, nacionalidades y profesiones).
- **2026-11-28** · (todos) Con Israel: regla nueva en CLAUDE.md (guardar en la bitácora y seguir en un chat nuevo para ahorrar créditos). Bitácora puesta al día.
- **2026-11-28** · (1) Copia de solo consulta del repo de Israel. Leído su molde (cinta, ciudades, casillas, escalera, vocabulario cerrado). Decidido: el plan de Anita entra en ese molde, semana por semana. Siguiente: las horas del A1 y la ruta de ciudades.
