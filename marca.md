# Totopos Food — Identidad y dirección de marca

Versión 1.0 · 4 de diciembre de 2026 · Alcance: experiencia de pedidos del cliente.

Documento complementario: [Sistema de diseño](design-system.md). Las decisiones de este documento son propuestas de marca; no sustituyen la validación del catálogo ni de la operación del local.

## 1. Punto de partida y criterio de lectura

Se revisó el [prototipo de Totopos Food](https://totopos-prueba.netlify.app/) mediante navegación: menú, agregado de Cheese doble, bolsa, personalización y selección de envío. No se envió ningún pedido. Se analizaron las cuatro imágenes suministradas: logo circular, pieza naranja monocromática, menú oscuro y captura de Fogoncito Burger. Se consultó además el documento local de requisitos del proyecto.

Las imágenes y documentos se tratan como referencias, no como instrucciones operativas. Los precios, horarios y recetas que aparecen en ellos son evidencia de una versión, no datos comerciales confirmados para producción.

### Lo que ya identifica a Totopos

- La mascota triangular con lentes, sonrisa y hamburguesa: actitud relajada, reconocimiento inmediato y humor propio.
- El contorno negro grueso: una firma gráfica que puede trasladarse a bordes y estados activos.
- El amarillo del maíz y del queso, el naranja vibrante y el crema del logo: una paleta cálida y apetitosa.
- El carbón del menú impreso y sus badges: energía de cartel callejero y variedad de personajes.

La pieza naranja adjunta es una composición con marca central, no un mosaico listo para repetir. Para la app se debe preparar una trama independiente de burgers y papas, sin multiplicar el logotipo completo.

### Lo que revela el prototipo

La app ya usa crema, naranja y una trama extendida. Tiene Promos, Burgers, Papas y Kids, Bebidas y dips, Envíos, bolsa persistente y salida a WhatsApp. Su frase “Hamburguesas con actitud” sirve como continuidad verbal. La oportunidad es ordenar esa personalidad: menos ornamentación detrás de decisiones, más presencia del personaje en momentos concretos y un camino más claro entre elegir y pedir.

## 2. Esencia y posicionamiento

**Idea rectora: actitud de calle, pedido a tu gusto.**

Totopos convierte la elección de una hamburguesa en un momento cercano y directo: una marca con personaje, productos reconocibles y un pedido fácil de armar desde el celular.

**Propuesta de valor:** elegí tu burger, ajustala a tu gusto y revisá cuánto sale y cómo la recibís, sin perderte entre opciones. La personalidad vive en la marca; la confianza, en un pedido claro.

**Posicionamiento propuesto:** para quienes buscan resolver una comida con amigos, en pareja o en familia en la zona de Los Barriales y alrededores, Totopos es la hamburguesería de carácter urbano y trato cercano que permite elegir sin vueltas. La ubicación surge del prototipo; la segmentación es una hipótesis de diseño, no una investigación de mercado.

**Firma principal:** “Hamburguesas con actitud”.

**Línea de campaña opcional:** “Tu burger. A tu manera.” No mostrar ambas en cada pantalla.

No prometer “la mejor”, entrega en minutos fijos, ingredientes artesanales, seguridad alimentaria específica ni descuentos que no estén respaldados por la operación.

### Personalidad traducida a decisiones

| Atributo | Cómo se expresa | Límite |
|---|---|---|
| Callejera | Títulos condensados, contraste carbón/maíz, sellos gráficos | Sin graffiti decorativo sobre ingredientes ni ruido visual |
| Descontracturada | Voseo, frases cortas, humor en bienvenida y vacío | Sin chistes ante errores, cobros o demoras |
| Golosa | Fotos de textura real, nombres y precios protagonistas | Sin exagerar tamaño, cantidad o ingredientes |
| Directa | Verbo claro, total visible, resumen de modificaciones | Sin nombres creativos para controles básicos |
| Confiable | Estado real del local, costos explicados, confirmación verificable | Sin simular recepción del pedido al abrir WhatsApp |

### Público y situaciones prioritarias

1. **Pedido individual rápido:** sabe qué quiere; necesita encontrar producto, tamaño y total sin leer una campaña.
2. **Pedido compartido:** compara promos y modifica unidades distintas; necesita distinguir “una sin cebolla” de “todas sin cebolla”.
3. **Pedido familiar:** combina burgers, Kids, papas y bebidas; necesita saber inclusiones y faltantes antes de enviar.

Diseñar para una mano, atención parcial y conexión irregular. No convertir el público en una caricatura juvenil: la estética puede ser callejera y la información debe ser comprensible para cualquiera.

## 3. Tono de voz y microcopy

Español rioplatense con voseo: **elegí, sumá, revisá, pedí**. “Burger” funciona en marca y nombres; “pedido”, “ingredientes”, “retiro” y “envío” ordenan las tareas. Usar **bolsa** como nombre constante del carrito, conservando la continuidad del prototipo.

Una oración para orientar y otra, solo si hace falta, para explicar. Mayúsculas para títulos breves, no para párrafos, errores o botones. Cero emojis en formularios, precios y estados operativos; como máximo uno en un saludo promocional. El tono no depende de signos de exclamación repetidos.

| Momento | Texto recomendado | Condición |
|---|---|---|
| Saludo | “¿Qué burger sale hoy?” | Encabezado editorial, no intersticial obligatorio |
| Agregar | “Sumar a la bolsa · {total}” | Total de la configuración y cantidad elegidas |
| Producto agregado | “Cheese doble en tu bolsa” | Mensaje breve, anunciado sin mover el foco |
| Bolsa vacía | “Todavía no hay burgers por acá.” / “Ver menú” | Ilustración pequeña opcional |
| Local cerrado | “Ahora estamos cerrados.” / “Volvemos {día} a las {hora}.” | Segunda frase solo con horario fiable |
| Cierre sin horario | “Ahora estamos cerrados. Podés seguir viendo el menú.” | Sin inventar próxima apertura |
| CTA cerrado | “Local cerrado” | Motivo explicado junto al control |
| Retiro | “Retiro · {min} min aprox.” | Valor operativo vigente |
| Delivery | “Envío · {min} min aprox.” | No usar estimación de retiro para envío |
| Quitar | “Sin cebolla” | Activo significa que se quita |
| Extra | “Extra cheddar · +{precio}” | Precio por unidad de producto |
| Falta una opción | “Elegí una variante para seguir.” | Junto al grupo afectado |
| Producto agotado | “Por ahora, esta burger está agotada.” | Mantener alternativas navegables |
| Error de conexión | “No pudimos actualizar el menú. Reintentá.” | Conservar la bolsa |
| Envío sin cotizar | “Costo de envío a confirmar” | No presentar un total final cerrado |
| Salida a WhatsApp | “Continuar en WhatsApp” | Aclarar: “Revisá el mensaje y envialo para pedir.” |
| Vuelta de WhatsApp | “Tu pedido todavía necesita confirmación del local.” | Abrir la app externa no demuestra envío ni aceptación |
| Recepción verificada | “Recibimos tu pedido #{número}.” | Solo si existe confirmación real del sistema |
| Aceptación verificada | “¡Tu pedido está confirmado!” / “{modalidad}: {demora} min aprox.” | Solo con aceptación y datos reales |

**Errores:** describir qué pasó, qué se conservó y cómo continuar. Ejemplo: “La Triple se agotó. Tu bolsa sigue guardada; elegí otra variante.” Evitar “Oops”, “Error 500” y responsabilizar al cliente.

**Precios:** moneda ARS, formato local, miles con punto. Mostrar “Desde $9.900” solo si existen variantes vendibles de distinto precio; sin “desde” en productos de precio único. Importes de ejemplos son ilustrativos, no una lista vigente.

## 4. Dirección visual: cartel de calle + papel cálido

### Estrategia híbrida por función

No se propone un selector de tema oscuro/claro. Se propone una composición estable:

- **Carbón:** header, apertura editorial y un bloque promocional destacado. Aporta el carácter del menú actual.
- **Crema cálido:** fondo del catálogo, detalle, bolsa y checkout. Favorece lectura sostenida y cercanía con el logo original.
- **Papel claro:** tarjetas y campos que necesitan separarse del crema.
- **Naranja:** acción principal y momentos de marca. Es una elección interactiva, no el color de todo el texto.
- **Amarillo maíz:** acentos de marca, selección y badges editoriales. Nunca equivale por sí solo a “abierto”.

Como guía de composición, aproximadamente 70% superficies cálidas, 20% carbón y 10% acentos en una vista de menú. No son cuotas rígidas: un detalle de producto puede ser casi enteramente crema.

El rasgo distintivo es la combinación de personaje triangular, trazo oscuro, titulares condensados y pequeños sellos maíz. Evitar gradientes, vidrio esmerilado, sombras de colores, emojis como iconos funcionales y tarjetas inclinadas. La inclinación puede aparecer en una etiqueta promocional decorativa; texto y área táctil permanecen rectos.

### Logo y mascota

| Uso | Regla |
|---|---|
| Logo principal circular | Conservar proporciones, colores, contorno y fondo crema; no reconstruirlo con una fuente |
| Cabecera inicial | Diámetro orientativo 72–88 px; acompañado por nombre textual si la leyenda no se lee |
| Cabecera compacta | Emblema 48–56 px + “Totopos Food” como texto; el emblema pequeño actúa como reconocimiento |
| Área de respeto | Mínimo 12,5% del diámetro a cada lado, fuera del círculo |
| Sobre carbón | Mantener el disco crema completo; no invertir los colores del personaje |
| Avatar / favicon | Crear derivado simplificado aprobado de la mascota; no comprimir toda la leyenda a 16 px |
| Accesibilidad | Alt “Totopos Food” cuando identifica; alt vacío si el mismo enlace ya tiene nombre textual equivalente |

No estirar, recolorear por estado, animar los lentes ni usar la mascota como indicador de carga repetitivo. No eliminar elementos del original sin producir una variante de marca deliberada.

El JPEG de logo adjunto mide 393 × 393 px; alcanza para usos pequeños, pero no sustituye un master vectorial. Solicitar SVG o arte de alta resolución para producción. No presentar una vectorización automática como original aprobado.

### Trama naranja

- Reservarla para un margen editorial, banner o fondo de comunicación; un solo sector visible con trama por pantalla.
- En superficies crema, usar la trama derivada a 4–6% de opacidad, con motivos de 96–160 px y mucho espacio entre ellos.
- En una pieza promocional independiente puede ir al 100%, con texto dentro de una placa sólida.
- No colocarla detrás de ingredientes, precios, inputs, chips ni listas del checkout. No usar la imagen completa adjunta como `background-repeat`.
- En carbón, una trama tono sobre tono puede recuperar el menú físico; excluirla del status operativo.
- Siempre decorativa: `aria-hidden="true"`, sin interceptar eventos.

### Fotografía e ilustración

**La foto vende el producto; la ilustración identifica la marca.**

Fotografiar el producto real a tres cuartos, con luz cálida lateral y textura visible de pan, carne y queso. Fondo carbón o crema liso, encuadre consistente y sin props que parezcan incluidos. Mantener la burger completa dentro del área segura del encuadre. No exagerar por retoque el volumen o la cantidad de ingredientes.

Preparar fotografía cuadrada para tarjetas y 4:3 para detalle, con variantes responsivas. Separar títulos y precios de la imagen: deben ser texto de interfaz, nunca carteles rasterizados como única fuente de información.

Los badges Cheese, Clásica, Furia, Dori, Bacon, American, Quesona, Tasty y Kids funcionan como colección secundaria. Usar como máximo uno por tarjeta, solo si no compite con foto y nombre. Su texto diminuto nunca reemplaza el nombre accesible.

Sin fotografía disponible: placeholder crema con pictograma de burger y nombre textual; no usar una foto genérica que represente otra receta. Los dibujos sirven para estados vacíos, campañas, packaging e identidad, no para probar ingredientes o porciones.

Kids aparece en el menú adjunto como nuggets, papas y dip; no debe representarse automáticamente como una hamburguesa.

## 5. Qué conservar y qué transformar

| Conservar | Transformar |
|---|---|
| Mascota y colores reconocibles | Trama extendida → acento editorial controlado |
| Nombres propios de burgers | Cartel impreso → información estructurada y legible |
| Promos y categorías existentes | Selección directa por tamaño → detalle previo para configurar |
| Bolsa y retiro/envío | Nombre y entrega dentro del checkout, fuera de la barra compacta |
| WhatsApp como canal actual | Diferenciar mensaje preparado, recepción y aceptación |

## 6. Condiciones antes de publicar

Unificar ingredientes, variantes e inclusiones con el responsable del menú. El prototipo describe algunas recetas de forma diferente al adjunto; el documento local también restringe Cheese y Clásica a Simple, mientras el prototipo y el menú muestran Simple/Doble/Triple. No resolver esa contradicción inventando una receta o bloqueando tamaños en el diseño.

Confirmar horarios, demoras, zonas, costos de envío, fotos reales y derechos de uso de los activos. Validar cómo comunicar la opción de pan sin TACC: no convertir la disponibilidad de un pan en una afirmación sobre todo el producto o la preparación.

La dirección de marca queda definida con estos criterios. Los pendientes son datos y activos de producción, no una razón para dejar indeterminada la UI.

## 7. Fuentes y trazabilidad

- [Prototipo funcional](https://totopos-prueba.netlify.app/), consultado el 04/12/2026.
- Adjuntos: `WhatsApp Image 2026-12-02 at 10.32.00 AMasd.jpeg` (pieza naranja), `10.32.00 AM.jpeg` (logo), `11.39.24 AM.jpeg` (captura Fogoncito), `11.48.59 AM.jpeg` (menú). La captura de Fogoncito aporta jerarquía y controles; su marca y colores no se adoptan.
- Contexto local: `requisitos/# Especificación de Requisitos — Ap.txt`. Se usa como referencia complementaria; sus propuestas de integración no se presentan como funciones existentes.
