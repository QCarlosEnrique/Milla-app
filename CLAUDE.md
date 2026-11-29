# Milla-app — Instrucciones para Claude Code

App de estudio para Millaray (nivel básico, currículum chileno).
Un solo archivo: `index.html` contiene todo el CSS, HTML y JS.

## Flujo de contenido nuevo

Cuando el usuario diga "procesa el contenido nuevo" o similar:

1. Listar archivos en `content/pendiente/`
2. Por cada archivo:
   - Si es PDF → usar skill `anthropic-skills:pdf` para extraer texto
   - Si es imagen (jpg, png, etc.) → leer directamente con Read tool (Claude es multimodal)
3. Identificar el tema y la materia según el contenido extraído
4. Generar preguntas nuevas en el formato existente del banco (ver abajo)
5. Insertar las preguntas en `index.html` dentro del bloque de datos correspondiente
6. Mover el archivo procesado de `content/pendiente/` a `content/procesado/`

## Estructura de preguntas en index.html

### Inglés — bloques en `ENG_BLOCKS`
```js
{
  icon: '🎯', title: 'Título del bloque',
  desc: 'Descripción breve',
  color: 'linear-gradient(135deg,#8e44ad,#2980b9)', shadow: '#5b2c6f',
  questions: [
    // Selección múltiple:
    { text: 'Pregunta o frase', type: 'mc', opts: ['A','B','C','D'], correct: 0 },
    // Verdadero/Falso:
    { text: 'Afirmación', type: 'tf', correct: true, explanation: 'Explicación breve' },
  ]
}
```

### Matemática — generadores en funciones `genMult`, `genDiv`, `genCombo`
Las preguntas se generan dinámicamente. Si el contenido nuevo incluye
un tipo de operación no cubierto, agregar un nuevo generador o ampliar
los templates existentes en la función correspondiente.

## Entrenador de vocabulario (repetición espaciada) — Unit 4

Motor aparte del banco de preguntas, en el mismo `index.html`. Prefijo `vt-` / `VT_`
en CSS, IDs y funciones. Pantallas: `vt-home-screen`, `vt-session-screen`,
`vt-result-screen`. Se entra desde el botón `.vt-entry` en `eng-blocks-screen`.

### Por qué existe
Millaray tiene (evaluación psicopedagógica, abril 2026) **memoria/atención p15,
reflexividad p1 y ortografía p15**. Eso manda el diseño:

- **Reflexividad p1 → freno anti-impulso.** Las opciones nacen con la clase
  `locked` y sólo se habilitan tras `VT_THINK_MS` (1,3 s). No borrar esto: la
  selección múltiple rápida premia justo su patrón de falla.
- **Ortografía p15 → tolerancia.** `vtGrade()` acepta distancia de edición 1
  como `'almost'`: cuenta como acierto pero no sube de nivel y le muestra la
  escritura correcta. Nunca endurecer a comparación exacta.
- **Memoria p15 → repetición espaciada real** con persistencia. Sin
  `localStorage` el motor no sirve de nada.

### Datos
```js
{ l:'instr', e:'choose', s:'elegir', x:'Choose the correct words.', a:['pick'] }
// l = capa (VT_LAYERS) · e = inglés · s = español
// x = ejemplo real del libro (opcional) · a = otras respuestas aceptadas (opcional)
```

Capas en `VT_LAYERS`: `instr` (instrucciones del libro), `weather`, `trip`,
`basic` (palabras que el libro da por sabidas), `gram`.

**La capa `instr` es la más importante y la que suele olvidarse.** Millaray no
sabía qué era *choose*: sin el metalenguaje del enunciado no puede resolver el
ejercicio aunque domine la materia. Al agregar una unidad nueva, incluir siempre
sus verbos de instrucción.

### Algoritmo
Leitner de 7 niveles (`VT_INTERVALS`, de 1 min a 35 días). Acierto sube un nivel;
fallo baja dos y la palabra se reencola una vez dentro de la misma sesión;
usar pista mantiene el nivel. Se considera "aprendida" desde `VT_KNOWN_LVL` (3).
El modo de ejercicio sale del nivel (`vtModeFor`): reconocer → elegir en inglés →
completar letras → escribir completa.

Estado en `localStorage['milla_vocab_u4_v1']` como
`{ palabra: {lvl, due, right, wrong} }`. **Si cambias la forma del estado, sube la
versión de la clave** — si no, los datos viejos rompen el motor.

### Para agregar otra unidad
Duplicar el patrón con su propia clave de `localStorage` y su propio array, o
añadir un campo `u:` (unidad) a los items y filtrar por él. No mezclar unidades
en el mismo mazo sin un filtro: la sesión debe poder acotarse a lo que entra en
la prueba.

## Armar oraciones (sentence builder) — Unit 4

Segundo motor, prefijo `sb-` / `SB_`. Pantallas `sb-home-screen`,
`sb-session-screen`, `sb-result-screen`. Entra por `.sb-entry`.

Ataca el otro problema de Millaray: **el orden de las palabras** (dónde va el
verbo, el sujeto, el auxiliar). Ordenar fichas es imposible de adivinar, a
diferencia de la selección múltiple — por eso este formato y no otro.

```js
{ id:'q1', p:'canq', s:'¿Puedes poner música fuerte en tu casa?',
  t:['can','you','play','loud music','at home','?'],
  f:'Can you play loud music at home?',
  r:'En la pregunta "can" va PRIMERO, antes del sujeto.' }
// t = fichas EN ORDEN CORRECTO (se barajan al renderizar)
// f = oración final bien escrita · r = la regla que enseña
```

**Las fichas agrupan el contenido, no lo atomizan.** `'loud music'` y
`'at home'` van como una sola ficha: la decisión que debe practicar es la
estructura, no barajar artículos. Pero `'more'` y `'dangerous'` van separadas
porque ahí *sí* está la regla que se enseña. Al agregar oraciones, separar
sólo lo que enseña algo.

**Evitar oraciones con más de un orden válido** (p. ej. "worse for you than X"
vs "worse than X for you"): el comparador exige orden exacto y marcaría como
error algo correcto.

Patrones en `SB_PATTERNS`: `comp`, `sup`, `canq`, `must`, `alsotoo`.
Progreso en `localStorage['milla_sentences_u4_v1']` = `{id:{ok,fail}}`;
dominada con `SB_MASTERED` (2) aciertos **sin pista**. Usar pista da puntos
pero no cuenta para dominarla; fallar resetea `ok` a 0.

Al comprobar, se marcan en rojo (`.wrong-pos`) sólo las fichas que quedaron en
la posición equivocada — no la frase entera. Eso le señala el error exacto
(típico: poner el sujeto antes de `can`).

## Materias disponibles para activar (actualmente "Próximamente")
- Lenguaje (`card-lang`) — onclick apunta a `showComingSoon('lang')`
- Ciencias (`card-sci`) — onclick apunta a `showComingSoon('sci')`
- Historia (`card-hist`) — onclick apunta a `showComingSoon('hist')`

Para activar una materia:
1. Quitar `showComingSoon(...)` del onclick y el badge "Próximamente"
2. Crear pantalla de temas similar a la de Inglés
3. Agregar banco de preguntas en el JS

## GitHub Pages
La app está publicada en https://qcarlosenrique.github.io/Milla-app/
**Después de cada modificación exitosa al index.html, hacer siempre:**
```bash
git add index.html
git commit -m "descripción del cambio"
git push origin main
```
Los cambios tardan 1-3 minutos en verse en la web. Recarga forzada con Ctrl+Shift+R.

## Convenciones
- Todo el texto en español (excepto Inglés que es bilingüe)
- Tono motivador, nombre "Millaray" en los mensajes de feedback
- Mantener el estilo visual existente (colores por materia definidos en CSS)
- No crear archivos nuevos — todo va en `index.html`

## Ensayo Prueba Global (pg-) — Matemática

Motor aparte, prefijo `pg-` / `PG_`. Pantallas `pg-intro-screen`, `pg-quiz-screen`,
`pg-result-screen`; se entra por `.pg-entry` en `mode-screen`. Banco en `PG_PREGUNTAS`:

```js
{ eje:'F', t:'Título', q:'Texto con {7/8} o {1 1/2}', fig: fn opcional que devuelve SVG/HTML,
  opts:['A','B','C','D'], ok:1, err:['error que delata A', null, ...], exp:'paso a paso' }
```

`err[ok]` debe ser `null` y todos los demás deben tener texto: el informe al papá usa esa
etiqueta. Estado en `localStorage['milla_pg_global_mate_v1']`. Al entregar hace
`POST /api/app/milla/resultado` (plataforma familiar), que guarda y avisa por Telegram
(`server/plataforma/resultados.py` en el servidor). Para una prueba nueva, cambiar el campo
`prueba` del POST, porque el servidor compara contra el intento anterior de la misma prueba.

Hay varias pruebas en `PG_TESTS` (`mate`, `leng`, `ing`, `ref`), cada una con su `key` de localStorage, `prueba` (id), `ejes`, `preguntas` y pantalla de vuelta (`back`). `pgT()` devuelve la activa; `pgOpenIntro('leng')` la cambia. Una pregunta puede llevar `txt` (texto de lectura que se muestra arriba). Entradas directas por hash: `#prueba-global` (mate), `#prueba-lenguaje` (leng) y `#prueba-ingles` (ing: units 5-8 de We Belong 1, botón arriba en `eng-blocks-screen`, `back: 'eng-blocks-screen'`). Para agregar otra prueba: nuevo banco + entrada en `PG_TESTS` + un botón que llame a `pgOpenIntro('<id>')`.

**Modo práctica (`practica: true`, p. ej. `ref` = refuerzo de matemática, hash `#refuerzo-mate`).** Corrige al tiro: al primer error marca la alternativa en rojo, muestra la pista `h` de la pregunta y vuelve a bloquear 1,3 s antes del segundo intento; tras el segundo intento muestra `exp`. La nota es del **primer intento** (`answers`); `final`, `intentos`, `fallos` y `res` guardan el resto, y el detalle lleva `segundo` (corrigió con la pista), que el servidor usa para la línea "Con la pista corrigió sola N de M". `chk: true` muestra el recordatorio "¿usé todos los datos?" (`PG_CHK`). Las preguntas de práctica necesitan `h` además de `err` y `exp`. Si cambias la forma del estado de práctica, sube la versión de la `key`.

**Armar oraciones dentro de pg- (`tipo: 'arma'`, prueba `pin`, hash `#practica-ingles`).** Práctica de Inglés units 5-8 (`PG_PREG_PIN`): oraciones con fichas + textos de lectura, corrección **solo al entregar** (no es `practica: true`). Una pregunta de fichas lleva `w` (fichas en orden correcto, una por palabra o auxiliar, en minúscula salvo I y nombres propios, sin puntuación), `x` (ficha trampa opcional), `xe` (qué delata usar la trampa), `alt` (otros órdenes válidos: obligatorio si hay una expresión de tiempo que puede ir al inicio), `f` (oración final), `r` (regla), `ctx` (pregunta dada, para respuestas cortas) y `g` (tipo: `af`/`pr`/`le`, se resume en `porTipo` con `tipos` de `PG_TESTS`). El orden barajado queda en `pg.orden` y la respuesta es la lista de índices. `ej` apunta a `PG_EJEMPLOS`: el ejemplo guía sale abierto en la primera pregunta de ese tipo y plegado en las demás. El servidor escribe "armó «…»" para estas y agrupa el error por el paréntesis final (`eligió la ficha trampa`, `orden de las palabras`, `dejó la oración incompleta`).
