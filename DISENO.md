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
- **Qué enseña:** inteligencia artificial, diseño con Canva, edición de video y contenido para redes. **Todo es 100% virtual** (confirmado por el cliente el 15 de diciembre de 2026). Los videos son tutoriales cortos con un profesor a cámara.
- **Público:** emprendedores, docentes y jóvenes que quieren crear contenido profesional y usar IA en su trabajo.
- **Canal de venta:** WhatsApp (enlaces wa.link en todas las bios).

## 2. Activos visuales de la marca

- **Logo:** una «P» blanca con un rayo naranja-fuego atravesándola, dentro de un círculo negro, con «PotenciaTe» debajo.
- **Colores:** negro puro, naranja intenso (fondo de la publicación de bienvenida), turquesa (portada de Facebook) y blanco. El rayo del logo pasa de naranja a rojo fuego.
- **Textura:** líneas topográficas finas (curvas de nivel) sobre el naranja o el negro.
- **Recursos gráficos:** globos de diálogo blancos, píldoras negras con texto blanco («Aprende Haciendo»), etiquetas naranjas sobre fotos, íconos de apps (Canva, ChatGPT, Gemini, CapCut).
- **Tipografía en sus piezas:** sans geométrica muy pesada, a menudo en cursiva y en mayúsculas.

## 3. Dirección (versión 3, 15 de diciembre de 2026)

El cliente pidió una página «no tan cuadrada», más parecida a otras páginas de cursos, y aclaró que trabajan 100% virtual. La versión anterior (bandas a sangre, reglas negras, piezas con borde duro) se reemplaza por formas suaves: paneles redondeados separados del borde, tarjetas con miniatura, píldoras y una mancha orgánica naranja.

### Color

| Nombre | Hex | Uso |
|---|---|---|
| Naranja potencia | `#FF9A1F` | Color de marca: botones principales, mancha de la portada, panel de contacto, burbujas de respuesta. Siempre con texto negro. |
| Fuego | `#F2541B` | Solo en el rayo del logo y las viñetas de empresas. |
| Turquesa | `#2CC5CB` | Segundo color: categoría Diseño, panel «Cómo funciona», burbuja del profesor. Texto `#062b2c`. |
| Negro tinta | `#111111` | Texto, panel de empresas, botones secundarios. |
| Naranja suave / Turquesa suave | `#FFF0DC` / `#DCF5F6` | Fondos de paneles en modo claro (en oscuro: `#2B1C08` / `#0C2829`). |
| Verde WhatsApp | `#25D366` | Solo en el botón flotante y en «Enviar por WhatsApp», para que se reconozca al instante. |

### Tipografía

- **Bricolage Grotesque** 700–800 para títulos: grotesca de terminaciones suaves, cercana y con carácter, en tipo oración.
- **Figtree** 400–700 para texto: redonda y muy legible en celular. 17 px, interlineado 1.6.
- Escala: 15 · 17 · 20 · 24 · 34–56 (secciones) · 44–84 (portada).

### Forma

- Radios: 999 px en botones, filtros, píldoras y encabezado; 32 px en tarjetas y paneles; 22 px en ventanas y pasos; 14 px en campos.
- Sombras suaves y cálidas solo en elementos que flotan (encabezado, tarjetas de curso, formulario).
- Las secciones de color son paneles redondeados con margen lateral, no bandas a sangre.

## 4. Composición

```
 ╭──────────────────────────────────────────────────────╮
 │ ⚡ PotenciaTe   Cursos  Cómo funciona … (Inscríbete) │  encabezado flotante (píldora)
 ╰──────────────────────────────────────────────────────╯
  (● Cursos 100% virtuales y en vivo)        ╭─ mancha naranja ─╮
  Aprende haciendo,                          │ ┌ clase en vivo ┐ │
  desde donde estés                          │ │ pantalla  🧑‍🏫 │ │
  texto…                                     │ └───────────────┘ │
  (Ver cursos) (Hablar con un asesor)        │  💬 alumno  💬 profe│
  ▶ En vivo  ▶ Grabaciones  ▶ Certificado    ╰──────────────────╯

            Cursos y talleres  (Todos)(IA)(Diseño)(Edición)
  ╭─────────╮ ╭─────────╮ ╭─────────╮   tarjetas con miniatura de color,
  │miniatura│ │miniatura│ │miniatura│   etiqueta de categoría, duración,
  │ título  │ │ título  │ │ título  │   «En vivo» y botón ancho
  ╰─────────╯ ╰─────────╯ ╰─────────╯

  ╭── panel turquesa: Cómo funciona  (1)(2)(3)(4) en tarjetas ──╮
            Así son las clases: 3 tarjetas suaves (en vivo, grabadas, empresas)
  ╭── panel negro: Capacitación para empresas | lista en píldoras ──╮
            Preguntas frecuentes como chat
  ╭── panel naranja con curvas de nivel: Reserva tu cupo | formulario ──╮
                                                              (🟢 WhatsApp flotante)
```

Títulos de sección centrados (como en las páginas de cursos); el texto largo, alineado a la izquierda.

## 5. Principios

1. **Una clase en vivo como portada.** Lo memorable es la ventana de videollamada sobre la mancha naranja: muestra en un vistazo que todo es virtual y en vivo, y que se aprende haciendo.
2. **Suave pero con marca.** Formas redondeadas y paneles separados; el naranja, el negro y el rayo mantienen la identidad.
3. **WhatsApp siempre a mano.** Botón flotante, enlaces con ícono y formulario que arma el mensaje.
4. **Movimiento:** solo los dos globos del chat de la portada aparecen al cargar y el punto «En vivo» parpadea; todo se desactiva con «reducir movimiento». Las tarjetas se elevan solo al pasar el cursor.

## 6. Revisión contra lo genérico

- *Riesgo:* el «kit SaaS» de tarjetas idénticas con sombra gris. **Respuesta:** las tarjetas llevan miniaturas de color por categoría con formas de la marca, y la sombra es cálida y solo en lo que flota.
- *Riesgo:* portada con cifras grandes y degradado. **Respuesta:** no hay cifras; la portada muestra cómo es una clase.
- *Riesgo:* etiquetas en mayúsculas sobre cada título. **Respuesta:** no hay etiquetas sobre títulos; solo una píldora en la portada que dice lo importante (100% virtual).
- *Riesgo:* números en todo. **Respuesta:** solo en «Cómo funciona», que es una secuencia.

## 7. Decisiones de contenido

- **100% virtual:** se quitaron «Presencial en Lima», el aula, el networking presencial y la modalidad presencial. «Modalidades» pasa a «Así son las clases» (en vivo, grabadas, para empresas en línea). El formulario pregunta si es para la persona o para su empresa.
- **Nueva pregunta frecuente:** «¿Las clases son presenciales?», con la respuesta de que todo es virtual.
- **Cursos de ejemplo** alineados con lo que enseña la marca (IA, diseño, edición). Siguen marcados como ejemplo hasta tener la oferta real.
- **Contacto:** WhatsApp +51 953 873 357 y correo potenciate275@gmail.com, tomados de sus redes y aprobados por el cliente el 14 de diciembre de 2026. Se enlazan Instagram, TikTok y Facebook.
- **Logo:** `logo.png`, el símbolo original que envió el cliente recortado en un disco negro, para que se lea igual sobre blanco y sobre negro. Sale de una imagen de 595 px: para imprimir hace falta el archivo original en vector.
- **Cabecera:** barra a todo el ancho pegada arriba, con el logo a 60 px (48 px en celular), a pedido del cliente.
- **Modo claro y oscuro:** la página sigue al dispositivo hasta que la persona elige con el botón de sol o luna; la elección se recuerda en ese navegador.
- **Portada:** la clase en vivo es una ilustración hecha con HTML y CSS. Las iniciales de los alumnos y los mensajes del chat son decorativos, no testimonios.
- No se agregan testimonios ni cifras: hay que pedirlos al cliente con permiso de los alumnos.
