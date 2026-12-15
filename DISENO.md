# Documento de diseño: landing de PotenciaTe Academy

## 1. Qué es la marca (según sus redes)

Revisado el 14 de diciembre de 2026 en las cuentas que indicó el cliente:

| Canal | Cuenta | Lo que dice |
|---|---|---|
| Instagram | [@potenciate.acc](https://www.instagram.com/potenciate.acc/) | «Consultorías, Capacitación y Asesoría. Aprende Canva + IA para crear contenido profesional». Destacadas: Cursos disponibles, Comunidad, Testimonios. |
| TikTok | [@potenciate.academy](https://www.tiktok.com/@potenciate.academy) | «PotenciaTe Academy. Aprende Inteligencia Artificial, Diseño, Edición y más». |
| Facebook | [potenciate.academy](https://www.facebook.com/potenciate.academy/) | «PotenciaTe, Asesoría, consultoría y capacitación», Lima. Asesor educativo. |

- **Nombre:** se escribe **PotenciaTe**, con la T mayúscula (el «Te» de «potencia-te»). En la portada de Facebook aparece como POTÉNCIATE.
- **Lema:** «Aprende haciendo» (publicación de bienvenida en Instagram).
- **Qué enseña:** inteligencia artificial, diseño con Canva, edición de video y contenido para redes. Los videos son tutoriales cortos con un profesor a cámara.
- **Público:** emprendedores, docentes y jóvenes que quieren crear contenido profesional y usar IA en su trabajo.
- **Canal de venta:** WhatsApp (enlaces wa.link en todas las bios).

## 2. Activos visuales de la marca

- **Logo:** una «P» blanca con un rayo naranja-fuego atravesándola, dentro de un círculo negro, con «PotenciaTe» debajo.
- **Colores:** negro puro, naranja intenso (fondo de la publicación de bienvenida), turquesa (portada de Facebook) y blanco. El rayo del logo pasa de naranja a rojo fuego.
- **Textura:** líneas topográficas finas (curvas de nivel) sobre el naranja o el negro.
- **Recursos gráficos:** globos de diálogo blancos, píldoras negras con texto blanco («Aprende Haciendo»), etiquetas naranjas sobre fotos, íconos de apps (Canva, ChatGPT, Gemini, CapCut).
- **Tipografía en sus piezas:** sans geométrica muy pesada, a menudo en cursiva y en mayúsculas.

## 3. Tokens

### Color

| Nombre | Hex | Uso |
|---|---|---|
| Naranja potencia | `#FF9A1F` | Color de marca. Fondo de la portada, botones principales, acentos. Siempre con texto negro. |
| Fuego | `#F2541B` | Solo en el rayo (degradado naranja a fuego). |
| Turquesa | `#2CC5CB` | Segundo color de marca. Banda de pasos, etiquetas de la categoría Diseño. Con texto negro. |
| Negro | `#000000` | Encabezado, empresas, textos. Es negro real, como en el logo. |
| Blanco | `#FFFFFF` | Fondo en modo claro, texto sobre negro. |
| Humo | `#F2F2F0` / `#151515` | Superficie secundaria en claro / oscuro. |

Reglas: el naranja y el turquesa nunca llevan texto blanco (no hay contraste suficiente). En modo oscuro el fondo pasa a negro y las superficies a `#151515`; la portada naranja no cambia.

### Tipografía

Una sola familia: **Archivo** (Google Fonts), que tiene eje de ancho y cursiva.

- **Display:** Archivo 900 cursiva, ancho expandido (125). Recupera el estilo pesado e inclinado de sus piezas.
- **Títulos de sección:** Archivo 800 cursiva expandida, en minúsculas normales (tipo oración).
- **Texto:** Archivo 400/500, ancho normal, 17 px, interlineado 1.6, máximo unos 65 caracteres por línea.

Escala: 17 · 20 · 26 · 40 · 64 · 120+ px (portada).

### Forma

- Radios: píldora (999 px) para botones, filtros y etiquetas, como sus píldoras. 22 px para las piezas de cursos. 28 px para los globos.
- Bordes de 2 px negros en los globos y las piezas, sin sombras grises difusas. Sombra sólida negra desplazada solo en el formulario.

## 4. Composición

```
┌──────────────────────────────────────────────────────────┐
│ ● PotenciaTe   Cursos Cómo… Modalidades Empresas  [Inscríbete] │  negro
├──────────────────────────────────────────────────────────┤
│  NARANJA + líneas topográficas                           │
│  Aprende                         ╭─────────╮             │
│  haciendo.                       │  ● P⚡  │  disco negro │
│  Talleres de IA, diseño…         ╰─────────╯  con el rayo │
│  [Ver cursos] (Hablar con asesor)                        │
│  (Clases en vivo) (Certificado) (Grupos reducidos)       │
├──────────────────────────────────────────────────────────┤
│  Cursos   (Todos)(IA)(Diseño)(Edición)                   │
│  ┌pieza┐ ┌pieza┐ ┌pieza┐   piezas tipo publicación:      │
│  │color│ │color│ │color│   cabecera del color de la      │
│  │título│ │título│ │título│ categoría y texto debajo     │
├──────────────────────────────────────────────────────────┤
│  TURQUESA  Cómo funciona  ①──②──③──④                    │
├──────────────────────────────────────────────────────────┤
│  Modalidades: 3 columnas con regla negra arriba           │
├──────────────────────────────────────────────────────────┤
│  NEGRO + topográficas  Empresas | lista con rayos         │
├──────────────────────────────────────────────────────────┤
│  Preguntas como chat: tu pregunta (globo derecho),        │
│  la respuesta de PotenciaTe (globo izquierdo) al abrir    │
├──────────────────────────────────────────────────────────┤
│  NARANJA  Reserva tu cupo  |  formulario blanco           │
└──────────────────────────────────────────────────────────┘
```

Alineación: todo a la izquierda, con una retícula de 12 columnas y máximo 1200 px. Solo la portada rompe la retícula con el titular a sangre.

## 5. Principios

1. **El naranja es la marca.** La portada es la publicación de bienvenida llevada a la web: naranja, curvas de nivel, el disco negro con el rayo y el lema enorme.
2. **Una sola audacia.** El titular «Aprende haciendo» es lo memorable; las demás secciones son calmadas y se apoyan en reglas negras y bastante aire.
3. **Hablar como en WhatsApp.** La venta ocurre por chat, así que las preguntas frecuentes se leen como una conversación y el formulario termina en «Enviar por WhatsApp».
4. **El rayo es el único adorno.** Aparece en el logo, en los ítems de la lista de empresas y en la animación de carga. No hay otros íconos decorativos.
5. **Movimiento:** una sola secuencia al cargar (el rayo cae y el titular entra). Se desactiva con «reducir movimiento».

## 6. Revisión contra lo genérico

- *Primera idea:* fondo negro con acento naranja en toda la página. Es el cliché «oscuro con un acento brillante». **Cambio:** el naranja es el fondo dominante de la portada y del contacto, el negro queda para encabezado y empresas, y el turquesa da una tercera banda.
- *Primera idea:* cursos en tarjetas idénticas con sombra. **Cambio:** piezas con cabecera de color por categoría, que imitan las publicaciones del feed, con borde negro y sin sombra.
- *Primera idea:* etiquetas en mayúsculas sobre cada título. **Cambio:** no hay etiquetas sobre los títulos; los títulos van en minúsculas tipo oración y cursiva.
- *Primera idea:* números 01/02/03 en todas partes. **Cambio:** solo en «Cómo funciona», que sí es una secuencia.

## 7. Decisiones de contenido

- **Cursos de ejemplo** alineados con lo que enseña la marca (IA, diseño, edición). Siguen marcados como ejemplo hasta tener la oferta real.
- **Contacto:** se mantienen el WhatsApp `51955555555` y el correo `informes@potenciate.example` como datos de ejemplo. Las redes muestran el WhatsApp real (+51 953 873 357) y el correo real; se reemplazan solo cuando el cliente lo apruebe.
- **Logo:** se dibuja una versión simple en SVG (disco negro con rayo). Conviene reemplazarla por el archivo original del logo.
- **Se quitó «Más elegida»** en la modalidad virtual: es una afirmación sin datos que la respalden.
- No se agregan testimonios ni cifras: las redes tienen una sección de testimonios, pero hay que pedirlos al cliente con permiso de los alumnos.
