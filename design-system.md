# Totopos Food — Design System mobile-first

Versión 1.0 · 4 de diciembre de 2026 · React + Tailwind CSS.

Dirección de marca: [marca.md](marca.md). Este documento define la experiencia propuesta del cliente, sus tokens, contratos y criterios de aceptación. No implementa la aplicación ni certifica accesibilidad del prototipo.

## 1. Auditoría funcional y alcance

### Observado en el prototipo

Revisión del [sitio de Netlify](https://totopos-prueba.netlify.app/) el 04/12/2026, incluyendo navegación y cambios locales de bolsa; no se envió un pedido. Inspección visual en viewport de escritorio y del árbol accesible; las medidas móviles que siguen son especificaciones propuestas, no resultados de pruebas en dispositivos.

| Área | Estado observado | Decisión de diseño |
|---|---|---|
| Header | Logotipo tipográfico, frase, Instagram, ubicación y estado “Cerrado · abre hoy a las 20:00” | Recuperar emblema, estado explícito y demoras por modalidad |
| Navegación | Anclas Promos, Burgers, Papas y Kids, Bebidas y dips, Envíos | Conservar arquitectura; navegación horizontal compacta |
| Promos | Carrusel con piezas gráficas, precio y botón sumar | Mantener carrusel manual; precio y condiciones también como texto |
| Burgers | Nombre, receta resumida y botones por tamaño que agregan inmediatamente | Card con precio desde y apertura de detalle configurable |
| Bolsa | Barra inferior con nombre, contador, panel desplegable, vaciar y cantidades | Barra mínima; nombre pasa al checkout |
| Personalización | Sheet desde la bolsa: ingredientes/aderezos, pan común/sin TACC, papas con/sin sal | Unificar en ProductSheet previo al agregado y reutilizar al editar |
| Entrega | Retiro o Envío; zona y dirección al elegir envío | Mantener elección; mostrar tarifa o cotización pendiente explícita |
| Finalización | Enlace `wa.me` con resumen y total | Conservar como adaptador actual, sin simular confirmación |
| Local cerrado | Se pudo sumar Cheese doble y generar enlace de WhatsApp pese al cierre | Regla propuesta: navegación disponible, agregado y envío bloqueados |

No se observaron pago integrado, confirmación transaccional, tracking, panel de stock ni demoras en vivo. El documento local los plantea como evolución; no son funcionalidades verificadas del prototipo.

### Diferencias de catálogo que deben resolverse

- Cheese y Clásica: menú adjunto y prototipo ofrecen Simple/Doble/Triple; requisitos locales indican solo Simple. La UI usa variantes configurables y no impone una regla por nombre.
- Las descripciones difieren: por ejemplo, Quesona en el adjunto enumera varios quesos distintos de los resumidos en el prototipo; American también tiene otra composición. Se necesita una receta canónica para texto, exclusiones y cocina.
- Kids es nuggets, papas y dip. No hereda variantes de burger.
- No copiar precios, horarios, zonas ni promesas de inclusión desde estas fuentes a constantes de componentes. Son datos administrables.

### Flujo objetivo

```text
Menú → Producto → Variante + personalización → Sumar
  ↑                                              ↓
Seguir eligiendo ← Bolsa: editar / quitar / cantidades
                         ↓
                  Entrega y contacto
                         ↓
                 Revisar costos y pedido
                         ↓
       Actual: continuar en WhatsApp → confirmación por el local
       Futuro: enviar a backend → recibido → aceptado / rechazado
```

Un único checkout continuo con secciones, sin login obligatorio. No agregar un paso exclusivo para marketing, upselling o registro. Pago, teléfono y seguimiento se activan cuando la integración y el negocio estén definidos.

## 2. Principios de composición

1. **Carbón para reconocer; crema para elegir.** Header oscuro, catálogo cálido, cards papel y sheets crema; no alternar el tema al abrir un producto.
2. **Un CTA dominante por contexto.** Menú: ver bolsa; detalle: sumar; checkout: continuar. La barra del menú queda oculta/inactiva bajo el modal.
3. **Nombre → ingredientes → precio → acción.** Imagen y display aportan apetito sin ocultar datos.
4. **Personalización antes del compromiso.** Entrar al detalle no agrega nada. Cerrar cancela el borrador; editar solo modifica al guardar.
5. **Estados reales.** Cierre, agotado, error y recepción son estados distintos, con texto propio.

## 3. Tokens de color

Paleta digital propuesta a partir de los activos, no muestreo certificado de impresión. Los colores de estados no sustituyen iconos y etiquetas.

| Token | HEX | Rol |
|---|---|---|
| primary | `#FF6B1A` | Naranja de acción principal |
| primary-hover | `#F05A0A` | Hover en dispositivos con puntero |
| primary-pressed | `#E85408` | Pulsación momentánea |
| secondary | `#FFC247` | Maíz: selección y énfasis de marca |
| surface-dark | `#211F1C` | Header y bloque editorial |
| surface-warm | `#FFF3DF` | Fondo base y modal |
| surface-paper | `#FFFCF6` | Cards e inputs |
| text-primary | `#211C17` | Texto sobre crema, naranja y maíz |
| text-muted | `#6C5C4E` | Descripciones y ayudas sobre fondos claros |
| text-inverse | `#FFF3DF` | Texto sobre carbón |
| border-subtle | `#D9CBB7` | Separadores decorativos; no delimita controles por sí solo |
| border-control | `#8C7B69` | Contornos identificables de inputs y chips |
| success / success-bg | `#24633F` / `#E5F2E8` | Abierto y confirmación real |
| warning / warning-bg | `#795000` / `#FFF0C2` | Demora o atención necesaria |
| closed / closed-bg | `#5C544C` / `#E9E2D8` | Cerrado y controles no disponibles |
| danger / danger-bg | `#A12824` / `#FDEBE7` | Error, rechazo y acción destructiva |
| focus | `#211C17` | Foco sobre superficies claras |

### Pares de contraste aprobados

Ratios calculados con luminancia relativa sRGB para colores sólidos; redondeados solo para mostrar. Revalidar si se modifica opacidad, fondo o token.

| Texto / fondo | Ratio aproximado | Uso |
|---|---:|---|
| text-primary / surface-warm | 15,39:1 | Lectura general |
| text-muted / surface-warm | 5,84:1 | Ingredientes y ayuda |
| text-muted / surface-paper | 6,25:1 | Texto secundario en card |
| text-primary / primary | 5,93:1 | CTA naranja |
| text-primary / primary-hover | 4,96:1 | Hover CTA |
| text-primary / primary-pressed | 4,59:1 | Pressed CTA |
| text-primary / secondary | 10,51:1 | Selección maíz |
| text-inverse / surface-dark | 14,98:1 | Header |
| success / success-bg | 6,21:1 | Abierto |
| warning / warning-bg | 6,25:1 | Demora |
| closed / closed-bg | 5,78:1 | Cerrado |
| border-control / surface-warm | 3,71:1 | Límite de controles |

**No usar blanco sobre naranja o amarillo, ni naranja como texto pequeño sobre crema.** Los enlaces sobre crema son tinta subrayada. Los precios son tinta; el naranja puede ser una placa, no su color de letra. Los fondos de estados llevan su texto oscuro correspondiente incluso dentro del header.

## 4. Tipografía

**Display:** [Barlow Condensed](https://fonts.google.com/specimen/Barlow+Condensed), peso 800, para nombres, títulos y precios destacados. Condensada, fuerte y legible; no intenta replicar las letras dibujadas del logo.

**UI:** [DM Sans](https://fonts.google.com/specimen/DM+Sans), pesos 400/500/700, para ingredientes, botones, opciones y formularios. Usar números tabulares en importes que cambian. Fuentes propuestas de Google Fonts; cargar únicamente pesos usados, con `font-display: swap`, cobertura de acentos y fallback del sistema. Preferir WOFF2 autoalojado en producción según política del proyecto.

| Estilo | Familia/peso | Tamaño / interlínea | Uso |
|---|---|---|---|
| hero | Display 800 | 40/42 px | Única frase de apertura; opcional |
| product-title | Display 800 | 36/38 px | Título del detalle |
| section | Display 800 | 28/32 px | Secciones de menú |
| card-title | Display 800 | 24/28 px | Nombre de producto |
| price | Display 800 | 28/32 px | Precio principal |
| body | UI 400 | 16/24 px | Ingredientes y campos |
| control | UI 700 | 16/20 px | CTA y variantes |
| label | UI 700 | 14/20 px | Grupos y estados |
| caption | UI 400 | 14/20 px | Ayuda secundaria |

Valores en `rem` en código (base de referencia 16 px); no bloquear tamaño raíz. Títulos display en mayúsculas por CSS, tracking `0.01em`; párrafos y controles en caja normal. No bajar precios ni ingredientes a 12 px. Los nombres largos pueden ocupar varias líneas; no comprimir la fuente ni recortar el título.

## 5. Geometría, elevación y movimiento

| Familia | Valores | Aplicación |
|---|---|---|
| Espaciado | 4, 8, 12, 16, 20, 24, 32, 40, 48, 64 px | Base 4 px; 16 margen mobile, 24 separación entre grupos, 32 entre secciones |
| Radios | 8, 12, 16, 24 px, 999 px | Etiqueta; botón/input; card; sheet superior; chip |
| Bordes | 1 px separadores; 2 px controles/selección | Grosor reservado desde default para evitar saltos |
| Elevación plana | Sin sombra | Cards de catálogo y campos |
| Sello | `0 3px 0 #211C17` | Solo CTA o promo destacada, no cada card |
| Flotante | `0 8px 24px rgb(33 28 23 / 14%)` | Barra de bolsa |
| Modal | `0 -8px 32px rgb(33 28 23 / 18%)` | Sheet |
| Movimiento | 120 ms controles; 200 ms sheet | `cubic-bezier(.2,0,0,1)`; sin rebote |
| Capas | 0 contenido; 20 categorías; 30 bolsa; 40 backdrop; 50 modal; 60 feedback | Nada interactivo del fondo por encima del modal |

**Neo-brutalismo suave:** borde oscuro nítido en selección y acciones; el relieve duro es escaso. Las sombras cálidas se reservan para elementos que flotan. No combinar sombra de sello y sombra difusa en el mismo componente.

`prefers-reduced-motion: reduce`: sin desplazamientos ni scroll suave. No autoplay de promos ni animación continua de mascota. En pulsación puede trasladarse el CTA 1 px y reducir su sombra, sin afectar al layout.

## 6. Implementación de tokens

### CSS base (independiente de Tailwind)

```css
:root {
  color-scheme: light;
  --tf-primary: #FF6B1A;
  --tf-primary-hover: #F05A0A;
  --tf-primary-pressed: #E85408;
  --tf-secondary: #FFC247;
  --tf-dark: #211F1C;
  --tf-warm: #FFF3DF;
  --tf-paper: #FFFCF6;
  --tf-ink: #211C17;
  --tf-muted: #6C5C4E;
  --tf-inverse: #FFF3DF;
  --tf-line: #D9CBB7;
  --tf-control: #8C7B69;
  --tf-success: #24633F;
  --tf-success-bg: #E5F2E8;
  --tf-warning: #795000;
  --tf-warning-bg: #FFF0C2;
  --tf-closed: #5C544C;
  --tf-closed-bg: #E9E2D8;
  --tf-danger: #A12824;
  --tf-danger-bg: #FDEBE7;
  --tf-focus: #211C17;
  --tf-font-display: "Barlow Condensed", "Arial Narrow", sans-serif;
  --tf-font-ui: "DM Sans", system-ui, sans-serif;
  --tf-space-1: .25rem;
  --tf-space-2: .5rem;
  --tf-space-3: .75rem;
  --tf-space-4: 1rem;
  --tf-space-5: 1.25rem;
  --tf-space-6: 1.5rem;
  --tf-space-8: 2rem;
  --tf-space-10: 2.5rem;
  --tf-space-12: 3rem;
  --tf-space-16: 4rem;
  --tf-radius-small: .5rem;
  --tf-radius-control: .75rem;
  --tf-radius-card: 1rem;
  --tf-radius-sheet: 1.5rem;
  --tf-radius-pill: 999px;
  --tf-shadow-stamp: 0 3px 0 #211C17;
  --tf-shadow-float: 0 8px 24px rgb(33 28 23 / 14%);
  --tf-shadow-sheet: 0 -8px 32px rgb(33 28 23 / 18%);
  --tf-overlay: rgb(33 31 28 / 64%);
  --tf-duration-fast: 120ms;
  --tf-duration-sheet: 200ms;
  --tf-ease: cubic-bezier(.2, 0, 0, 1);
  --tf-z-nav: 20;
  --tf-z-cart: 30;
  --tf-z-backdrop: 40;
  --tf-z-modal: 50;
  --tf-z-feedback: 60;
}
body { background: var(--tf-warm); color: var(--tf-ink); font-family: var(--tf-font-ui); }
:focus-visible { outline: 3px solid var(--tf-focus); outline-offset: 3px; }
.tf-dark { --tf-focus: #FFC247; }
.tf-price { font-variant-numeric: tabular-nums; }
.tf-safe-bottom { padding-bottom: max(1rem, env(safe-area-inset-bottom, 0px)); }
@media (prefers-reduced-motion: reduce) {
  .tf-motion { transition: none; animation: none; scroll-behavior: auto; }
}
```

### Adaptador Tailwind CSS 4

Importar Tailwind, incluir el bloque `:root` anterior y luego este mapeo. `@theme inline` conecta utilidades con variables semánticas según la [documentación de temas de Tailwind](https://tailwindcss.com/docs/theme). No mezclar este adaptador con configuración v3.

```css
@import "tailwindcss";
/* Incluir aquí el bloque CSS base anterior. */
@theme inline {
  --color-primary: var(--tf-primary);
  --color-primary-hover: var(--tf-primary-hover);
  --color-primary-pressed: var(--tf-primary-pressed);
  --color-secondary: var(--tf-secondary);
  --color-surface-dark: var(--tf-dark);
  --color-surface-warm: var(--tf-warm);
  --color-surface-paper: var(--tf-paper);
  --color-ink: var(--tf-ink);
  --color-muted: var(--tf-muted);
  --color-inverse: var(--tf-inverse);
  --color-line: var(--tf-line);
  --color-control: var(--tf-control);
  --color-success: var(--tf-success);
  --color-success-bg: var(--tf-success-bg);
  --color-warning: var(--tf-warning);
  --color-warning-bg: var(--tf-warning-bg);
  --color-closed: var(--tf-closed);
  --color-closed-bg: var(--tf-closed-bg);
  --color-danger: var(--tf-danger);
  --color-danger-bg: var(--tf-danger-bg);
  --font-display: var(--tf-font-display);
  --font-ui: var(--tf-font-ui);
  --radius-control: var(--tf-radius-control);
  --radius-card: var(--tf-radius-card);
  --radius-sheet: var(--tf-radius-sheet);
  --radius-pill: var(--tf-radius-pill);
  --shadow-stamp: var(--tf-shadow-stamp);
  --shadow-float: var(--tf-shadow-float);
  --shadow-sheet: var(--tf-shadow-sheet);
  --text-hero: 2.5rem;
  --text-hero--line-height: 2.625rem;
  --text-product: 2.25rem;
  --text-product--line-height: 2.375rem;
  --text-section: 1.75rem;
  --text-section--line-height: 2rem;
  --text-card: 1.5rem;
  --text-card--line-height: 1.75rem;
  --text-price: 1.75rem;
  --text-price--line-height: 2rem;
  --text-body: 1rem;
  --text-body--line-height: 1.5rem;
  --text-control: 1rem;
  --text-control--line-height: 1.25rem;
  --text-caption: .875rem;
  --text-caption--line-height: 1.25rem;
}
```

La escala estándar de espaciado Tailwind basada en `.25rem` coincide con la propuesta: `p-4`, `gap-2`, `space-y-6`. Para v3, conservar `:root` y mapear estos mismos valores en `theme.extend.colors`, `fontFamily`, `fontSize`, `borderRadius` y `boxShadow`; verificar versión del proyecto antes de integrar. Los snippets no son una migración automática de una app existente.

Ejemplo React de una acción principal con precio formateado (props ya calculadas por el estado del producto):

```tsx
type AddButtonProps = {
  totalCents: number;
  blockedReason?: string;
  busy?: boolean;
  onAdd: () => void;
};
const ars = new Intl.NumberFormat("es-AR", {
  style: "currency", currency: "ARS", maximumFractionDigits: 2,
  minimumFractionDigits: 0,
});
export function AddButton({ totalCents, blockedReason, busy = false, onAdd }: AddButtonProps) {
  return (
    <button type="button" disabled={Boolean(blockedReason) || busy}
      aria-busy={busy} onClick={onAdd}
      className="tf-motion min-h-14 w-full rounded-control border-2 border-ink
        bg-primary px-4 py-3 font-ui text-control font-bold text-ink
        hover:bg-primary-hover active:bg-primary-pressed
        disabled:cursor-not-allowed disabled:border-control
        disabled:bg-closed-bg disabled:text-closed">
      {busy ? "Sumando…" : blockedReason ?? `Sumar a la bolsa · ${ars.format(totalCents / 100)}`}
    </button>
  );
}
```

No aplicar opacidad global a disabled. La razón de bloqueo debe estar también como texto persistente junto al botón, no únicamente en tooltip. La carga bloquea doble activación; agregar a bolsa local normalmente es inmediato.

## 7. Layout responsive

| Viewport | Comportamiento |
|---|---|
| 320–767 px | Una columna, margen 16 px; detalle como bottom sheet; bolsa inferior |
| 768–1023 px | Catálogo de dos columnas, margen 24 px; modal centrado de hasta 640 px |
| ≥1024 px | Contenedor máximo 1120 px; dos o tres columnas según contenido, margen 32 px; checkout máximo 720 px |

Validar primero en 390 px y luego 320, 360 y 430 px. No esconder contenido importante entre breakpoints. La navegación de categorías puede desplazarse horizontalmente; el documento completo no.

Esquema mobile propuesto:

```text
┌────────────────────────────────┐
│ Emblema  TOTOPOS FOOD  Abierto │  carbón
│ Retiro: …     Envío: …         │
├────────────────────────────────┤
│ Promos  Burgers  Papas y Kids →│  crema / sticky
│ PROMOS                         │
│ [imagen] título · total        │
│ BURGERS                        │
│ [foto] CHEESE                  │
│        ingredientes           │
│        Desde $…     [Elegir]   │
│ …                              │
├────────────────────────────────┤
│ 2 productos · $…   [Ver bolsa] │  naranja, texto tinta
└────────────────────────────────┘
```

La cabecera inicial puede medir 104–136 px según contenido; no fijar altura que corte estados o zoom. Al desplazarse, conservar categorías y estado compacto solo si caben sin consumir más de unos 112 px. Usar `scroll-margin-top` acorde a la altura sticky real. La bolsa flota con margen lateral 16 px y respeta safe area; reservar su altura real más 16 px al final del contenido, incluso si el texto se envuelve.

## 8. Catálogo de componentes

### 8.1 Header / StatusBar

**Estructura:** emblema, nombre, estado y demoras. Instagram y horarios completos pasan al bloque informativo para no competir con pedir. Props: `storeStatus`, `pickup`, `delivery`, `nextOpening`, `updatedAt`.

- Abierto: badge verde claro, icono y “Abierto”. Demoras separadas y calificadas “aprox.”.
- Cerrado: badge neutral, “Cerrado” y próxima apertura si existe; sin demoras ficticias.
- Una modalidad pausada: “Envío no disponible”; retiro sigue habilitado si corresponde.
- Estado desconocido o desactualizado: “Estamos verificando disponibilidad”; bloquear envío hasta verificar, permitir explorar.
- No codificar estado solo con un punto de color. Actualizaciones significativas se anuncian en una región `role="status"`, sin anunciar cada segundo.
- Horario desde configuración y zona `America/Argentina/Mendoza` para el local; usar reloj/estado del servidor para disponibilidad comercial, no la zona del dispositivo del cliente.

### 8.2 CategoryNav y PromoCard

`CategoryNav`: enlaces reales a secciones, alto mínimo 44 px, espacio 8 px. Activo con placa maíz, texto tinta y marca visible; `aria-current="location"`. No usar rol tab si solo navega por anclas. Soportar teclado y dejar asomar la siguiente categoría en móvil.

`PromoCard`: imagen 4:3, nombre, inclusiones, precio total, precio por persona solo como dato secundario y CTA “Elegir promo”. Descuento únicamente calculado contra productos equivalentes vigentes. Carrusel manual con controles accesibles y sin autoplay; no obligar a arrastrar. Configurar cada burger de la promo por separado y pedir sabores/dips incluidos cuando corresponda; no aplicar una exclusión a todas por defecto.

### 8.3 ProductCard

**Tokens:** paper, ink, muted, line, radius-card. Padding 16 px; separación 12 px. En mobile foto de 96 × 96 px y bloque textual flexible (`min-width: 0`); si el contenido no cabe, apilar foto arriba. Desktop puede usar foto 4:3 de ancho completo.

Orden: nombre, ingredientes, inclusiones relevantes (“Incluye papas”, solo cuando esté confirmado), precio desde y acción. Descripción breve editorial de hasta 2–3 líneas; receta completa en detalle. No truncar alérgenos ni condiciones de precio.

Props mínimas: `product`, `availability`, `onConfigure`. “Desde” es el mínimo entre variantes **disponibles**; si todas están agotadas, mostrar estado en vez de precio de entrada engañoso.

- Default: papel y borde sutil; CTA “Elegir”, con nombre accesible “Elegir Cheese”.
- Producto sin decisiones: acción rápida “Sumar” solo cuando no hay variante ni personalización requerida; notificar resultado.
- Hover: enfatizar contorno, sin saltos ni escala de toda la tarjeta.
- Agotado: etiqueta “Agotado”, acción “Ver detalle”; detalle consultable con agregado bloqueado.
- Loading: skeleton conserva dimensiones, contenedor `aria-busy`; no fingir nombres o precios.
- Error de imagen: placeholder estable; error de catálogo: aviso + reintentar, sin borrar bolsa.

No hacer un botón que contenga otros botones. Puede haber un enlace/botón de título y un CTA hermano que abran el mismo detalle; limitar repetición de focos innecesarios.

### 8.4 ProductSheet / ProductModal

Mobile: ancho completo, radio superior 24 px, máximo `92dvh`; en viewport bajo o teclado abierto, puede ocupar `100dvh`. Desktop: modal hasta 640 px con radio 24 px. Backdrop oscuro al 64%. Interior `display: flex; flex-direction: column`; contenido `overflow-y: auto; min-height: 0`; footer fuera del scroll, nunca superpuesto a opciones.

**Orden de lectura:** foto 4:3 (máximo visual orientativo 180 px en mobile), nombre, receta, inclusiones, variantes, quitar, extras, pan/papas si aplican, cantidad, total/CTA. La foto se puede reducir en pantallas bajas. Cierre siempre visible con área 44 × 44 px. No reproducir el recorte de foto de la referencia si tapa información.

Props: `product`, `initialConfiguration?`, `mode: 'add' | 'edit'`, `storeStatus`, `onCommit`, `onClose`. Crear borrador independiente al abrir. En modo editar, CTA “Guardar cambios · {total}”. Si se cierra sin guardar, conservar la línea anterior.

Accesibilidad: diálogo modal con nombre mediante `aria-labelledby`, foco inicial en título con `tabIndex={-1}`, fondo inerte, foco contenido, Escape y botón de cierre; al cerrar devolver foco al disparador. Si fue eliminado, volver a la bolsa. No poner todo el contenido extenso en `aria-describedby`. Seguir el [patrón de diálogo modal WAI-ARIA](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/).

El gesto de arrastre es opcional y nunca el único cierre. Atrás del navegador debe cerrar primero el sheet sin sacar al usuario de la tienda; integrar con historial sin crear entradas por cada selección.

### 8.5 VariantSelector

Grupo `fieldset`/`legend` con radios nativos. Cada tarjeta muestra “Simple”, “Doble” o “Triple” y precio completo, no solo diferencia. Tres columnas solo si cada opción conserva un ancho mínimo de 88 px; en 320 px o con texto aumentado, pasar a una columna. Alto mínimo 80 px.

- Sin selección: papel, borde control de 2 px, precio tinta.
- Seleccionada: maíz, borde tinta de 2 px, radio marcado y texto/pictograma de selección; no depender del color.
- Agotada: estado neutral, texto “Agotada”, radio disabled. Opción no ofrecida por el producto: no renderizar.
- Nueva configuración: si hay varias opciones, ninguna preseleccionada; CTA explica “Elegí una variante”. Si hay una sola, seleccionarla y mostrarla como dato explícito.
- Edición: conservar variante original mientras siga disponible; si se agotó, pedir nueva selección, sin sustitución automática.

No mostrar Simple/Doble/Triple universalmente. Papas, Kids y bebidas usan sus propias opciones.

### 8.6 IngredientChip / ExtraOption / OptionGroup

Chips de exclusión: checkbox nativo estilizado, etiqueta “Sin cebolla”, alto mínimo 44 px, padding 12–16 px, gap 8 px y wrap. Default papel/borde control; checked maíz/borde tinta/check visible. La marca indica **quitar**, no agregar. Ayuda: “Marcá lo que querés sacar”. Solo listar ingredientes realmente removibles de esa receta.

Extras: grupo separado “Sumar extras”, etiqueta “Extra cheddar · +$…”. Checkbox si solo admite 0/1; contador si admite más, con límites visibles. No preseleccionar extras con costo. Deshabilitar agotados con explicación. Retirar ingrediente no descuenta precio salvo regla comercial explícita.

Pan y sal de papas: conservar opciones observadas cuando correspondan, como radios exclusivos. No ofrecerlas a productos incompatibles. Mostrar recargo si lo hay y no etiquetar toda la comida “sin TACC” solo por elegir un pan.

Las modificaciones se aplican por unidad configurada. “Cantidad 2” significa dos unidades idénticas; ofrecer “Agregar otra distinta” para crear una nueva configuración. En una promo, numerar “Burger 1”, “Burger 2” y permitir personalización independiente.

### 8.7 QuantityStepper

Botones menos/más de 44 × 44 px, número central de ancho mínimo 32 px, borde control y nombre accesible contextual (“Sumar una Cheese doble”). En detalle mínimo 1; menos disabled en 1. Máximo según disponibilidad/regla del negocio, nunca un número arbitrario silencioso.

En bolsa, bajar desde 1 elimina la línea y muestra “Producto quitado · Deshacer” durante 8 s; no usar contador negativo. Deshacer restaura la configuración y vuelve a validar disponibilidad. Cambio de cantidad no mueve foco. Anunciar cantidad y total mediante status breve.

### 8.8 StickyCartBar / CartSheet

Barra: cantidad total de unidades, subtotal y “Ver bolsa”. Alto mínimo 64 px, radio 16 px, fondo primary, tinta y sombra float. No campo de nombre ni formulario en esta barra. Si falta tarifa, decir “Subtotal” o “+ envío”, no “Total” ambiguo.

- Bolsa vacía: no ocupar permanentemente el pie; acceso a bolsa en navegación o encabezado abre vacío con “Ver menú”.
- Con productos: barra disponible al explorar; abrir CartSheet o página de bolsa.
- Local cierra: se conserva acceso para revisar/editar/quitar, pero no se agregan nuevas unidades ni se envía. Mostrar “Local cerrado” dentro de la bolsa.
- Modal abierto: barra del catálogo oculta e inerte; solo footer propio del modal activo.

Cada línea muestra producto, variante, precio, exclusiones, extras, pan/papas, cantidad y “Editar”. Las configuraciones diferentes nunca se fusionan. Fusionar solo si coinciden producto, variante y opciones ordenadas canónicamente. “Vaciar bolsa” permite deshacer; eliminar productos no debe requerir confirmaciones encadenadas.

### 8.9 CheckoutForm / OrderSummary

Una página o panel continuo, máximo 720 px, fondo crema y grupos separados 24 px:

1. **Entrega:** radios Retiro / Envío. Retiro muestra dirección real, indicaciones y demora; envío solicita zona y dirección, con referencia opcional. Lista inicial observada: Los Barriales, La Isla, Rodríguez Peña y Palmira; cargar desde configuración.
2. **Contacto:** nombre obligatorio; teléfono `type="tel"`, `autocomplete="tel"` cuando el canal lo requiera. No solicitar email ni cuenta sin necesidad operativa.
3. **Pago:** solo medios habilitados por el negocio, sin asumir pasarela. Si solo se informa el medio, elegirlo no equivale a pagar.
4. **Resumen:** líneas, subtotal, extras incluidos en líneas, envío, descuentos reales y total. Editar sin perder campos.
5. **Acción final:** “Continuar en WhatsApp · {total}” en el adaptador actual; “Enviar pedido · {total}” solo con integración transaccional.

Inputs: label visible, alto mínimo 48 px, texto 16 px, papel, borde control, radio 12 px. Errores con `aria-invalid` y `aria-describedby`; enfocar primer error al intentar continuar. Validar al salir del campo o al enviar, no regañar durante la primera pulsación. Autocomplete de nombre/dirección cuando corresponda.

Geolocalización es evolución del requisito local: ofrecer “Compartir ubicación” después de elegir envío y por acción explícita; si se deniega o falla, conservar dirección escrita y permitir continuar según cobertura. No bloquear lectura del menú ni pedir permiso al entrar.

**Costo de envío:** si existe tarifa, incluirla antes de continuar. Si depende de confirmación manual, mostrar “Subtotal $… + envío a confirmar”; CTA “Consultar pedido por WhatsApp”. No llamar a ese importe “total final”. En un checkout automático, bloquear confirmación hasta cotizar.

### 8.10 Button y feedback común

| Variante/estado | Visual | Conducta |
|---|---|---|
| Primary | Naranja + tinta, borde tinta | Única acción principal; alto mínimo 56 px |
| Secondary | Papel + tinta, borde control | Editar, volver; mínimo 44 px |
| Ghost | Tinta subrayada o icono con etiqueta | Ayuda y acciones terciarias |
| Destructive | danger sobre danger-bg | Quitar/vaciar claramente nombrado |
| Hover | primary-hover o borde tinta | Solo puntero; no requisito para entender |
| Pressed | primary-pressed; movimiento opcional 1 px | Feedback momentáneo, distinto de seleccionado |
| Focus-visible | Outline 3 px + offset 3 px | No eliminar outline ni recortarlo |
| Disabled | closed sobre closed-bg, sin opacidad | Sin acción; explicación persistente |
| Loading | Texto “Enviando…” + spinner opcional | `aria-busy`, evitar duplicación |
| Error | Mensaje inline danger y reintentar | Preservar configuración/campos |

Iconos lineales coherentes de 20–24 px, trazo 2 px; área interactiva mínima 44 px. Feedback exitoso `role="status"`; errores urgentes `role="alert"` sin alertas duplicadas. No mostrar un toast efímero como único lugar del error de envío.

## 9. Contratos de estado y precios

```ts
type StoreStatus = "open" | "closed" | "unknown";
type Availability = "available" | "sold-out" | "paused";
type Variant = {
  id: string; label: string; priceCents: number;
  availability: Availability;
};
type Extra = {
  id: string; label: string; priceCents: number;
  maxPerUnit: number; availability: Availability;
};
type Product = {
  id: string; name: string; description: string;
  imageUrl?: string; variants: Variant[];
  removableIngredients: { id: string; label: string }[];
  extras: Extra[]; availability: Availability;
};
type Configuration = {
  productId: string; variantId: string;
  removedIngredientIds: string[];
  extras: { id: string; quantityPerUnit: number }[];
  breadOptionId?: string; friesOptionId?: string;
  quantity: number;
};
```

Es un contrato mínimo orientativo, no el esquema completo del backend. Opciones de pan/papas deben resolverse contra catálogo con precio y disponibilidad; promos necesitan subconfiguraciones por unidad y bebidas/dips incluidos. Producto de precio único puede modelarse con variante interna única sin presentar selector ficticio.

**Cálculo:** `unitario = precioVariante + recargoPan + recargoPapas + Σ(precioExtra × cantidadExtraPorUnidad)`; `línea = unitario × cantidad`; `subtotal = Σ(líneas)`; `total = subtotal − descuentosValidados + envíoCotizado`. Importes enteros en centavos, presentación ARS. No descontar dos veces extras ni promos.

Ejemplo ilustrativo: base $12.900 + extra $1.000, cantidad 2 → línea $27.800; envío $1.500 → total $29.300. No son tarifas aprobadas. Quitar cebolla no cambia el importe salvo política configurada.

Para promociones de precio cerrado, ese precio es la base; no sumar de nuevo las burgers incluidas. Solo agregar recargos explícitos fuera de la inclusión. No inferir descuentos desde imágenes.

### Matriz de disponibilidad

| Condición | Explorar/configurar | Agregar | Continuar pedido |
|---|---|---|---|
| Abierto + variante disponible | Sí | Sí, si selección válida | Sí, con datos completos |
| Cerrado | Sí, como vista previa | No | No; conservar bolsa |
| Estado desconocido | Sí | No hasta verificar | No; reintentar estado |
| Variante agotada | Sí; alternativas visibles | No para esa variante | Revalidar líneas afectadas |
| Envío pausado, retiro activo | Sí | Sí | Solo retiro, elegido explícitamente |
| Error de red | Catálogo cacheado identificado | Borrador local si estado vigente; no prometer stock | Bloquear envío automático hasta recuperar conexión |

Cierre prevalece sobre envío, aunque ya hubiera una bolsa. No habilitar pedidos programados sin una política de negocio explícita. Revalidar estado, variantes y precios al confirmar; cambios requieren aceptación del nuevo resumen. No reservar stock al abrir un modal.

Para una futura API: enviar con clave de idempotencia, conservar ID de intento y consultar resultado tras timeout antes de repetir. La pantalla “Recibido” exige respuesta del servidor; “Confirmado” exige aceptación real según el flujo del local. No se define aquí cuándo descontar stock: ese punto sigue abierto en requisitos.

Para `wa.me`: mostrar resumen y explicación antes de salir. Abrir WhatsApp no prueba que el usuario envió el mensaje. No generar ID de pedido, countdown de cocina o estado “Confirmado” a partir de un clic.

## 10. Accesibilidad y ergonomía

- Objetivo de implementación: WCAG 2.2 AA. Texto normal ≥4,5:1; texto grande ≥3:1. El sistema propone 4,5:1 también para precios y títulos para simplificar usos. [Referencia W3C sobre contraste](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html).
- Objetivo propio táctil: 44 × 44 px mínimo en todos los controles, CTA principal 56 px, separación 8 px. Es más exigente que el mínimo AA de 24 px con excepciones; no confundirlos. [Referencia W3C sobre targets](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html).
- Iconos/contornos necesarios para identificar controles: contraste objetivo ≥3:1. Bordes sutiles solo decorativos.
- No usar color como única señal: check en selección, palabras Abierto/Cerrado/Agotado, error junto al campo.
- HTML nativo: botones para acciones, enlaces para navegación, radios para una opción, checkboxes para múltiples. Lectura DOM igual al orden visual.
- Un H1 de página, H2 de secciones, nombres de productos en H3; detalle con título asociado al diálogo. Idioma `lang="es-AR"`.
- Zoom 200% y reflow a 320 CSS px: sin recorte ni scroll horizontal de página; permitir crecimiento vertical de tarjetas y footer. Probar texto grande del sistema.
- Teclado: todas las funciones accesibles, foco visible, sin trampas salvo contención correcta dentro de modal. VoiceOver en Safari iOS y lector de escritorio como pruebas manuales.
- `viewport-fit=cover` y safe areas. Con teclado abierto, campo y error enfocado deben quedar visibles; evitar footers que cubran la entrada. Probar `dvh` y rotación.
- Precio dinámico en región `aria-live="polite"`, sin leer toda la ficha por cada chip. No llevar foco al total.
- Fotos con alt útil si aportan información; si son redundantes con nombre y receta adyacentes, alt vacío. Tramas y stickers ornamentales ocultos a tecnología asistiva.
- La disponibilidad alimentaria y exclusiones deben ser texto real; no confiar en badges ni imágenes. No inferir garantías de preparación a partir de un ingrediente removido.

## 11. Rendimiento y resiliencia

Presupuestos propuestos: miniaturas idealmente ≤60 KB, foto de detalle ≤160 KB y carga inicial de imágenes visibles ≤300 KB; revisar calidad real antes de comprimir más. AVIF/WebP con fallback, `srcset`, dimensiones reservadas y carga diferida bajo el primer viewport. No cargar todas las imágenes de detalle al abrir el menú.

No usar el afiche completo del menú como interfaz. Mantener contenido textual visible si falla una imagen o fuente. Precargar como máximo la fuente o imagen realmente crítica. Medir LCP y desplazamientos en móviles de gama media/red limitada antes de fijar presupuestos definitivos.

Persistir borrador de bolsa con versión de catálogo y reconciliar al regresar; no preservar precio antiguo como definitivo. Datos de contacto y dirección solo lo necesario para el flujo, sin guardarlos indefinidamente por defecto. Mensajes de conexión claros, reintento explícito y ninguna pérdida silenciosa de personalización.

## 12. Plan de adopción y definición de terminado

### Orden de implementación

1. Unificar catálogo y configuración operativa; preparar logo y fotos válidos.
2. Incorporar tokens, tipografía, botones, estados, campos y focos.
3. Migrar header, categorías y cards, manteniendo las secciones existentes.
4. Implementar ProductSheet con variantes, exclusiones, extras y edición por unidad.
5. Migrar bolsa y checkout, conservar adaptador WhatsApp y corregir cierre/costos pendientes.
6. Incorporar confirmación/seguimiento solo al existir integración real. El panel administrativo e impresión requieren una especificación aparte.

### Criterios verificables para desarrollo/QA

- [ ] En 320/390/430 px se leen título, precio y acción; no hay desborde de página.
- [ ] Footer y teclado no cubren chips, campos, errores ni último producto.
- [ ] Un producto con dos variantes no muestra una tercera inventada; Kids no muestra tamaños de burger.
- [ ] Elegir variante, extra y cantidad actualiza precio y anuncio accesible correctamente.
- [ ] Dos burgers con exclusiones distintas conservan líneas distintas; una promo permite personalizar cada unidad.
- [ ] Cerrar edición sin guardar conserva la bolsa anterior; guardar reemplaza la configuración correcta.
- [ ] Local cerrado conserva bolsa y bloquea agregado/envío; modalidad pausada no bloquea la alternativa operativa.
- [ ] Agotamiento o cambio de precio al finalizar produce explicación y revisión explícita, sin sustitución automática.
- [ ] Retiro no exige dirección de delivery; envío sin tarifa no presenta total definitivo.
- [ ] Abrir WhatsApp no muestra pedido confirmado; no se envían pedidos reales durante QA sin autorización operativa.
- [ ] Tab, Shift+Tab, Escape, foco de retorno y VoiceOver funcionan en el sheet.
- [ ] Zoom, reduced motion y fallo de imagen/fuente conservan la funcionalidad.
- [ ] Red lenta, offline y timeout conservan el borrador; reintentos de API no duplican pedidos.
- [ ] Pares de contraste usados en todos los estados mantienen los ratios objetivo.

### Estado de esta entrega

Se verificaron la estructura y los flujos observables del prototipo, la coherencia documental y los pares de contraste listados. Los snippets son especificación para integración; no se compilaron contra un repositorio React porque en este workspace solo se encontró el documento de requisitos. Las pruebas de UI anteriores son criterios de aceptación pendientes de la implementación.
