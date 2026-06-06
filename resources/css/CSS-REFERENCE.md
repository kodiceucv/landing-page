# 📚 Guía de Referencia CSS — Kodice Landing

> Documentación de estilos, tokens de diseño y arquitectura del proyecto.
> Tipografía: **Space Grotesk** (headings) + **Inter** (body) — Google Fonts
> Paleta: **Violeta eléctrico + Cyan** | Modo por defecto: claro con secciones oscuras

---

## 📁 Estructura de Archivos

```
css/
├── 1-base/
│   ├── variables.css       # Tokens de diseño (colores, degradados, tipografía, espaciado, radios)
│   ├── reset.css           # Normalización cross-browser
│   └── typography.css      # Escala tipográfica, headings, párrafos, links
│
├── 2-layout/
│   ├── main-layout.css     # Estructura general (contenedor, secciones, grid base)
│   ├── navbar.css          # Barra de navegación superior
│   ├── hero.css            # Sección hero / banner principal
│   └── footer.css          # Footer
│
├── 3-components/
│   ├── buttons.css         # Botones y sus variantes
│   ├── forms.css           # Inputs, selects, labels, validación
│   ├── cards.css           # Cards genéricas reutilizables
│   ├── team-card.css       # Profile cards de integrantes del equipo
│   ├── alerts.css          # Alertas inline (info, success, warning, danger)
│   ├── toast.css           # Notificaciones temporales
│   ├── modal.css           # Modales / overlays
│   └── utilities.css       # Helpers: display, flex, spacing, width
│
├── 4-pages/
│   └── pages.css           # Estilos específicos por página (dividir si escala)
│
├── 5-responsive/
│   └── responsive.css      # Media queries globales
│
└── main.css                # Importación ordenada de todos los archivos
```

> **Regla de crecimiento:** Si `pages.css` supera ~150 líneas o hay más de 3 páginas con
> estilos propios, dividir en archivos individuales: `home.css`, `contacto.css`, etc.

---

## 🎨 Variables CSS (`1-base/variables.css`)

### Tipografía

```css
--font-heading: 'Space Grotesk', sans-serif;
--font-body:    'Inter', sans-serif;
```

> Importar en `main.css` antes de todo:
> `@import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Inter:wght@400;500;600&display=swap');`

### Colores Base

| Variable           | Valor    | Uso                                        |
| ------------------ | -------- | ------------------------------------------ |
| `--bg-primary`     | #f8f7ff  | Fondo general (tinte violeta muy sutil)    |
| `--bg-secondary`   | #f0effe  | Secciones alternas                         |
| `--surface`        | #ffffff  | Cards, modales, navbar                     |
| `--border`         | #ddd8f8  | Inputs, divisores, bordes                  |
| `--border-dark`    | #3b2f6e  | Bordes sobre fondos oscuros                |

### Colores de Texto

| Variable            | Valor    | Uso                               |
| ------------------- | -------- | --------------------------------- |
| `--text-primary`    | #13111f  | Headings, texto principal         |
| `--text-secondary`  | #3d3660  | Párrafos, subtítulos              |
| `--text-muted`      | #7c6faa  | Labels, placeholders, metadatos   |
| `--text-on-dark`    | #e9e4ff  | Texto sobre fondos oscuros/navy   |
| `--text-on-accent`  | #ffffff  | Texto sobre botones de acento     |

### Colores de Acento — Violeta

| Variable          | Valor    | Uso                                    |
| ----------------- | -------- | -------------------------------------- |
| `--violet`        | #7c3aed  | Acento principal, CTAs                 |
| `--violet-light`  | #a78bfa  | Hover, highlights, texto sobre oscuro  |
| `--violet-dark`   | #5b21b6  | Pressed, énfasis fuerte                |
| `--violet-soft`   | #ede9fe  | Fondos sutiles, badges, chips          |

### Colores de Contraste — Cyan

| Variable        | Valor    | Uso                                        |
| --------------- | -------- | ------------------------------------------ |
| `--cyan`        | #06b6d4  | Contraste, links, highlights secundarios   |
| `--cyan-light`  | #22d3ee  | Hover sobre fondos oscuros                 |
| `--cyan-dark`   | #0891b2  | Énfasis, bordes activos                    |
| `--cyan-soft`   | #e0f9ff  | Fondos sutiles en modo claro               |

### Colores de Fondo Oscuro (secciones hero, footer, CTA)

| Variable       | Valor    | Uso                                        |
| -------------- | -------- | ------------------------------------------ |
| `--dark-base`  | #0f0c29  | Fondo más oscuro (hero, footer)            |
| `--dark-mid`   | #302b63  | Variante media de secciones oscuras        |
| `--dark-card`  | #1e1a35  | Cards y superficies sobre fondo oscuro     |
| `--dark-soft`  | #13111f  | Secciones oscuras suaves (no hero)         |

### Degradados

| Variable              | Valor                                              | Uso                                          |
| --------------------- | -------------------------------------------------- | -------------------------------------------- |
| `--grad-hero`         | linear-gradient(135deg, #0f0c29, #302b63, #24243e) | Fondo del hero y footer                      |
| `--grad-accent`       | linear-gradient(90deg, #7c3aed, #06b6d4)           | Botón primario, highlights                   |
| `--grad-accent-hover` | linear-gradient(90deg, #5b21b6, #0891b2)           | Hover del botón primario                     |
| `--grad-text`         | linear-gradient(90deg, #a78bfa, #22d3ee)           | Texto de heading con degradado (clip)        |
| `--grad-card`         | linear-gradient(135deg, #1e1a35, #2d2657)          | Cards oscuras con profundidad                |
| `--grad-subtle`       | linear-gradient(135deg, #f8f7ff, #ede9fe)          | Fondo sutil en secciones claras              |

> **Uso de `--grad-text` en CSS:**
> ```css
> .heading-gradient {
>   background: var(--grad-text);
>   -webkit-background-clip: text;
>   -webkit-text-fill-color: transparent;
>   background-clip: text;
> }
> ```

### Colores de Estado

| Variable          | Valor    | Uso            |
| ----------------- | -------- | -------------- |
| `--success-color` | #4caf50  | Éxito          |
| `--success-bg`    | #e8f5e8  | Fondo de éxito |
| `--success-dark`  | #2e7d32  | Texto de éxito |
| `--warning-color` | #ff9800  | Advertencia    |
| `--warning-bg`    | #fff3e0  | Fondo warning  |
| `--warning-dark`  | #e65100  | Texto warning  |
| `--danger-color`  | #f44336  | Error/peligro  |
| `--danger-bg`     | #ffebee  | Fondo de error |
| `--danger-dark`   | #c62828  | Texto de error |
| `--info-color`    | #06b6d4  | Información (usa --cyan) |
| `--info-bg`       | #e0f9ff  | Fondo info     |
| `--info-dark`     | #0891b2  | Texto info     |

### Espaciado

| Variable        | Valor | 
| --------------- | ----- |
| `--spacing-xs`  | 4px   |
| `--spacing-sm`  | 8px   |
| `--spacing-md`  | 16px  |
| `--spacing-lg`  | 24px  |
| `--spacing-xl`  | 40px  |
| `--spacing-2xl` | 64px  |

> Escala base 4px, estándar para landing pages.

### Tamaños de Fuente

| Variable           | Valor | Uso típico              |
| ------------------ | ----- | ----------------------- |
| `--font-size-xs`   | 12px  | Labels pequeños         |
| `--font-size-sm`   | 14px  | Texto secundario, muted |
| `--font-size-base` | 16px  | Cuerpo de texto         |
| `--font-size-md`   | 18px  | Párrafos destacados     |
| `--font-size-lg`   | 22px  | Subtítulos              |
| `--font-size-xl`   | 28px  | Títulos de sección      |
| `--font-size-2xl`  | 40px  | Heading principal hero  |

### Radios

| Variable        | Valor  | Uso                          |
| --------------- | ------ | ---------------------------- |
| `--radius-sm`   | 4px    | Inputs, badges               |
| `--radius-md`   | 8px    | Cards, botones               |
| `--radius-lg`   | 16px   | Cards grandes, modales       |
| `--radius-xl`   | 24px   | Team cards (borde externo)   |
| `--radius-full` | 9999px | Pills, avatares              |

### Sombras

| Variable       | Valor                                 | Uso                  |
| -------------- | ------------------------------------- | -------------------- |
| `--shadow-sm`  | 0 1px 3px rgba(124,58,237,0.08)       | Cards sutiles        |
| `--shadow-md`  | 0 4px 16px rgba(124,58,237,0.15)      | Cards hover, navbar  |
| `--shadow-lg`  | 0 8px 32px rgba(124,58,237,0.22)      | Modales              |
| `--shadow-glow`| 0 0 24px rgba(124,58,237,0.35)        | Botón primario hover, elementos destacados |

> Las sombras usan el tono violeta como base para mantener coherencia cromática.

### Dimensiones de Layout

| Variable           | Valor  |
| ------------------ | ------ |
| `--navbar-height`  | 64px   |
| `--container-max`  | 1200px |
| `--container-md`   | 800px  |

---

## 🧱 Layout (`2-layout/`)

### Main Layout (`main-layout.css`)

| Clase            | Descripción                                                           |
| ---------------- | --------------------------------------------------------------------- |
| `.container`     | Contenedor centrado, max `--container-max`, padding lateral           |
| `.container-md`  | Contenedor angosto para formularios y contenido centrado              |
| `.section`       | Sección de página con padding vertical `--spacing-2xl`                |
| `.section-dark`  | Sección con fondo `--grad-hero`, texto `--text-on-dark`               |
| `.section-alt`   | Sección con fondo `--grad-subtle`                                     |
| `.grid-2`        | Grid de 2 columnas (colapsa a 1 en móvil)                             |
| `.grid-3`        | Grid de 3 columnas (colapsa a 1 en móvil)                             |

### Navbar (`navbar.css`)

| Clase                 | Descripción                                                        |
| --------------------- | ------------------------------------------------------------------ |
| `.navbar`             | Barra fija, fondo `--surface` con borde inferior `--border`        |
| `.navbar.scrolled`    | Al hacer scroll: fondo semitransparente con blur + `--shadow-md`   |
| `.navbar-container`   | Contenedor interior del navbar                                     |
| `.navbar-brand`       | Logo / nombre del sitio                                            |
| `.navbar-nav`         | Lista de links de navegación                                       |
| `.navbar-link`        | Link individual, hover con color `--violet-light`                  |
| `.navbar-link.active` | Link activo con color `--violet` y borde inferior                  |
| `.navbar-cta`         | Botón CTA con `--grad-accent`                                      |
| `.navbar-toggle`      | Botón hamburguesa (solo móvil)                                     |
| `.navbar-menu`        | Menú colapsable en móvil                                           |
| `.navbar-menu.open`   | Menú desplegado en móvil                                           |

### Hero (`hero.css`)

| Clase            | Descripción                                                           |
| ---------------- | --------------------------------------------------------------------- |
| `.hero`          | Sección hero, fondo `--grad-hero`, altura mínima 90vh                 |
| `.hero-content`  | Contenedor del texto y CTA, centrado                                  |
| `.hero-title`    | Heading principal con `.heading-gradient` aplicado                    |
| `.hero-subtitle` | Subtítulo, color `--text-on-dark`, tamaño `--font-size-md`            |
| `.hero-cta`      | Grupo de botones del hero                                             |
| `.hero-image`    | Imagen / ilustración decorativa (opcional)                            |
| `.hero-badge`    | Chip o badge pequeño sobre el título (ej: "Nuevo →")                  |

### Footer (`footer.css`)

| Clase                 | Descripción                                    |
| --------------------- | ---------------------------------------------- |
| `.footer`             | Footer con fondo `--dark-base`                 |
| `.footer-grid`        | Grid de columnas del footer                    |
| `.footer-brand`       | Columna con logo y descripción                 |
| `.footer-links`       | Columna de links agrupados                     |
| `.footer-links-title` | Título de grupo, color `--violet-light`        |
| `.footer-link`        | Link individual, hover con `--cyan-light`      |
| `.footer-bottom`      | Barra inferior con copyright, borde `--border-dark` |

---

## 🔘 Botones (`3-components/buttons.css`)

| Clase            | Descripción                                                        |
| ---------------- | ------------------------------------------------------------------ |
| `.btn`           | Base: padding, border-radius, transición suave                     |
| `.btn-primary`   | Fondo `--grad-accent`, sombra `--shadow-glow` en hover             |
| `.btn-secondary` | Borde `--violet`, fondo transparente, texto `--violet`             |
| `.btn-cyan`      | Borde `--cyan`, fondo transparente, texto `--cyan-dark`            |
| `.btn-dark`      | Fondo `--dark-card`, texto `--text-on-dark` (para secciones claras)|
| `.btn-ghost`     | Sin borde ni fondo, texto `--violet-light`, hover sutil            |
| `.btn-sm`        | Tamaño pequeño                                                     |
| `.btn-lg`        | Tamaño grande (CTAs de hero)                                       |
| `.btn:disabled`  | Estado deshabilitado, opacidad reducida                            |

### Jerarquía por contexto

```
Sobre fondo claro:   btn-primary > btn-secondary > btn-ghost
Sobre fondo oscuro:  btn-primary > btn-cyan      > btn-ghost
CTA principal hero:  btn-primary btn-lg
Acciones secundarias: btn-ghost o btn-secondary btn-sm
```

### Ejemplo de Uso

```html
<!-- Hero: primario + secundario sobre oscuro -->
<a href="#servicios" class="btn btn-primary btn-lg">Ver servicios</a>
<a href="#contacto" class="btn btn-cyan btn-lg">Contáctanos</a>

<!-- Sección clara -->
<button class="btn btn-secondary">Saber más</button>
<button class="btn btn-ghost">Ver demo →</button>
```

---

## 📝 Formularios (`3-components/forms.css`)

| Clase                 | Descripción                                              |
| --------------------- | -------------------------------------------------------- |
| `.form-group`         | Contenedor de campo con espaciado inferior               |
| `.form-label`         | Etiqueta, color `--text-secondary`                       |
| `.form-control`       | Input, textarea, select — borde `--border`, focus `--violet` |
| `.form-select`        | Select con flecha personalizada                          |
| `.form-hint`          | Texto de ayuda debajo del campo, color `--text-muted`    |
| `.form-error`         | Mensaje de error, color `--danger-dark`                  |
| `.form-control.error` | Input en estado de error, borde `--danger-color`         |
| `.form-row`           | Fila de dos campos lado a lado                           |

### Ejemplo de Uso

```html
<div class="form-group">
  <label class="form-label" for="email">Correo electrónico</label>
  <input type="email" id="email" class="form-control" placeholder="tu@email.com" />
  <span class="form-hint">Te responderemos en menos de 24 horas.</span>
</div>

<div class="form-group">
  <label class="form-label" for="nombre">Nombre</label>
  <input type="text" id="nombre" class="form-control error" />
  <span class="form-error">Este campo es obligatorio.</span>
</div>
```

---

## 🎴 Cards (`3-components/cards.css`)

Cards de propósito general para features, servicios, pricing, etc.

| Clase           | Descripción                                                        |
| --------------- | ------------------------------------------------------------------ |
| `.card`         | Base: fondo `--surface`, `--shadow-sm`, radio `--radius-lg`        |
| `.card:hover`   | Eleva sombra a `--shadow-md`, borde `--violet` sutil               |
| `.card-dark`    | Fondo `--grad-card`, texto `--text-on-dark`                        |
| `.card-accent`  | Borde superior con `--grad-accent` (3px), para destacar una opción |
| `.card-header`  | Zona superior de la card                                           |
| `.card-body`    | Contenido principal                                                |
| `.card-footer`  | Zona inferior, generalmente con acción                             |
| `.card-icon`    | Icono con fondo `--violet-soft`, color `--violet`                  |
| `.card-title`   | Título, fuente `--font-heading`                                    |
| `.card-text`    | Texto descriptivo, color `--text-secondary`                        |

### Ejemplo de Uso

```html
<!-- Feature card -->
<div class="card">
  <div class="card-icon">🚀</div>
  <div class="card-body">
    <h3 class="card-title">Desarrollo rápido</h3>
    <p class="card-text">Entregamos soluciones en tiempo récord sin sacrificar calidad.</p>
  </div>
</div>

<!-- Card destacada (pricing, plan recomendado) -->
<div class="card card-accent">
  <div class="card-body">
    <h3 class="card-title">Plan Pro</h3>
  </div>
  <div class="card-footer">
    <a href="#" class="btn btn-primary">Comenzar</a>
  </div>
</div>
```

---

## 👤 Team Cards (`3-components/team-card.css`)

Componente dedicado para los perfiles del equipo en la sección de la home.
Layout horizontal fijo: foto a la izquierda — nombre, datos y redes a la derecha.

> Se usa archivo separado de `cards.css` porque tiene estructura interna propia
> y no comparte lógica con las cards genéricas.

### Clases Principales

| Clase                  | Descripción                                                        |
| ---------------------- | ------------------------------------------------------------------ |
| `.team-grid`           | Grid contenedor de todos los team cards                            |
| `.team-card`           | Card de perfil horizontal, radio `--radius-xl`, `--shadow-sm`      |
| `.team-card:hover`     | Eleva a `--shadow-md`, borde izquierdo `--violet` de 3px           |
| `.team-card-photo`     | Contenedor de foto cuadrado, radio `--radius-lg`                   |
| `.team-card-photo img` | Imagen del integrante, `object-fit: cover`                         |
| `.team-card-info`      | Columna derecha: nombre, datos, redes                              |
| `.team-card-name`      | Nombre completo, fuente `--font-heading`, color `--text-primary`   |
| `.team-card-role`      | Rol o cargo, color `--violet`, tamaño `--font-size-sm`             |
| `.team-card-bio`       | Descripción breve, color `--text-secondary` (opcional)             |
| `.team-card-socials`   | Contenedor de iconos de redes sociales                             |
| `.team-card-social`    | Icono individual, hover con color `--cyan`                         |

### Variantes

| Clase              | Descripción                                                   |
| ------------------ | ------------------------------------------------------------- |
| `.team-card-dark`  | Fondo `--dark-card`, textos adaptados a fondo oscuro          |

### Ejemplo de Uso

```html
<div class="team-grid grid-2">
  <div class="team-card">
    <div class="team-card-photo">
      <img src="foto.jpg" alt="Madgen Adrian Del Castillo Choqque" />
    </div>
    <div class="team-card-info">
      <h3 class="team-card-name">Madgen Adrian Del Castillo Choqque</h3>
      <span class="team-card-role">Desarrollador Frontend</span>
      <p class="team-card-bio">Algunos datos sobre el integrante.</p>
      <div class="team-card-socials">
        <a href="#" class="team-card-social">
          <img src="icons/github.svg" alt="GitHub" />
        </a>
        <a href="#" class="team-card-social">
          <img src="icons/linkedin.svg" alt="LinkedIn" />
        </a>
        <a href="#" class="team-card-social">
          <img src="icons/twitter.svg" alt="Twitter / X" />
        </a>
      </div>
    </div>
  </div>
</div>
```

---

## 🪟 Modales (`3-components/modal.css`)

| Clase                   | Descripción                                                     |
| ----------------------- | --------------------------------------------------------------- |
| `.modal-overlay`        | Fondo oscuro semitransparente (`--dark-base` a 80% opacidad)    |
| `.modal-overlay.open`   | Estado visible (display + fade in)                              |
| `.modal`                | Contenedor, fondo `--surface`, `--shadow-lg`                    |
| `.modal-header`         | Header con borde inferior `--border` y título                   |
| `.modal-title`          | Título, fuente `--font-heading`                                 |
| `.modal-close`          | Botón "×", hover con color `--violet`                           |
| `.modal-body`           | Contenido del modal                                             |
| `.modal-footer`         | Zona de acciones (botones)                                      |
| `.modal-sm`             | Modal angosto (confirmaciones)                                  |
| `.modal-lg`             | Modal amplio (formularios largos)                               |

---

## 🚨 Alertas (`3-components/alerts.css`)

| Clase            | Descripción                                   |
| ---------------- | --------------------------------------------- |
| `.alert`         | Alerta base con borde izquierdo de 4px        |
| `.alert-info`    | Borde y texto `--cyan`, fondo `--info-bg`     |
| `.alert-success` | Éxito                                         |
| `.alert-warning` | Advertencia                                   |
| `.alert-danger`  | Error                                         |

---

## 🔔 Toast Notifications (`3-components/toast.css`)

### Características

- Posición: fixed, top-right (`--navbar-height + 12px` desde arriba)
- Auto-cierre: 3 segundos
- Animación: slide-in desde la derecha
- Clickeable para cerrar
- Z-index: 10000

### Variantes

| Clase            | Uso                                               |
| ---------------- | ------------------------------------------------- |
| `.toast`         | Base: fondo `--dark-card`, borde `--border-dark`  |
| `.toast-success` | Éxito                                             |
| `.toast-error`   | Error                                             |
| `.toast-warning` | Advertencia                                       |
| `.toast-info`    | Borde y ícono `--cyan`                            |

### Función JS recomendada

```javascript
function showToast(message, type = 'info', duration = 3000) {
  const toast = document.createElement('div');
  toast.className = `toast toast-${type}`;
  toast.textContent = message;
  document.body.appendChild(toast);
  setTimeout(() => toast.remove(), duration);
  toast.addEventListener('click', () => toast.remove());
}
```

---

## 🛠️ Utilidades (`3-components/utilities.css`)

### Display

| Clase             | Descripción             |
| ----------------- | ----------------------- |
| `.d-none`         | `display: none`         |
| `.d-block`        | `display: block`        |
| `.d-flex`         | `display: flex`         |
| `.d-grid`         | `display: grid`         |
| `.d-inline-block` | `display: inline-block` |

### Flexbox

| Clase              | Descripción                      |
| ------------------ | -------------------------------- |
| `.flex-column`     | `flex-direction: column`         |
| `.flex-row`        | `flex-direction: row`            |
| `.justify-center`  | `justify-content: center`        |
| `.justify-between` | `justify-content: space-between` |
| `.align-center`    | `align-items: center`            |
| `.flex-wrap`       | `flex-wrap: wrap`                |
| `.gap-sm`          | `gap: var(--spacing-sm)`         |
| `.gap-md`          | `gap: var(--spacing-md)`         |
| `.gap-lg`          | `gap: var(--spacing-lg)`         |

### Texto

| Clase               | Descripción                    |
| ------------------- | ------------------------------ |
| `.text-center`      | `text-align: center`           |
| `.text-muted`       | Color `--text-muted`           |
| `.text-violet`      | Color `--violet`               |
| `.text-cyan`        | Color `--cyan`                 |
| `.text-on-dark`     | Color `--text-on-dark`         |
| `.heading-gradient` | Degradado `--grad-text` en texto (requiere background-clip) |

### Espaciado

| Clase             | Descripción                |
| ----------------- | -------------------------- |
| `.mb-1` → `.mb-4` | `margin-bottom` escalonado |
| `.mt-1` → `.mt-4` | `margin-top` escalonado    |
| `.py-1` → `.py-4` | `padding` vertical         |
| `.px-1` → `.px-4` | `padding` horizontal       |

### Width

| Clase     | Descripción    |
| --------- | -------------- |
| `.w-100`  | `width: 100%`  |
| `.w-auto` | `width: auto`  |

---

## 📄 Páginas (`4-pages/pages.css`)

Archivo único hasta que el proyecto escale. Organizar con comentarios por sección:

```css
/* =============================
   HOME
   ============================= */

/* =============================
   CONTACTO
   ============================= */

/* =============================
   [NOMBRE DE PÁGINA]
   ============================= */
```

---

## 📱 Responsive (`5-responsive/responsive.css`)

### Breakpoints

| Nombre   | Valor               | Dispositivo objetivo                |
| -------- | ------------------- | ----------------------------------- |
| Tablet   | `max-width: 1024px` | Tablets landscape, laptops pequeños |
| Mobile   | `max-width: 768px`  | Tablets portrait, móviles grandes   |
| Mobile S | `max-width: 480px`  | Móviles estándar                    |

### Comportamientos automáticos

- Navbar colapsa a hamburguesa, menú con fondo `--dark-base`
- Grids de 2 y 3 columnas colapsan a 1 columna
- Hero reduce `--font-size-2xl` y ajusta altura mínima
- `.btn-lg` en hero ocupa 100% en móvil
- Modales ocupan casi toda la pantalla en móvil
- Toast ocupa ancho completo con márgenes en móvil
- Team cards cambian a layout vertical en móvil (foto arriba centrada, info abajo)

---

## 🔍 Búsqueda Rápida

| Busco...                               | Está en...                      |
| -------------------------------------- | ------------------------------- |
| Tokens de color, degradados, fuente    | `1-base/variables.css`          |
| Reset y normalización                  | `1-base/reset.css`              |
| Escala tipográfica                     | `1-base/typography.css`         |
| Navbar superior                        | `2-layout/navbar.css`           |
| Sección hero                           | `2-layout/hero.css`             |
| Layout, contenedor, grids              | `2-layout/main-layout.css`      |
| Footer                                 | `2-layout/footer.css`           |
| Botones                                | `3-components/buttons.css`      |
| Formularios e inputs                   | `3-components/forms.css`        |
| Cards genéricas (features, pricing)    | `3-components/cards.css`        |
| Perfiles del equipo                    | `3-components/team-card.css`    |
| Alertas inline                         | `3-components/alerts.css`       |
| Notificaciones temporales              | `3-components/toast.css`        |
| Modales / overlays                     | `3-components/modal.css`        |
| Helpers (d-none, mb-2, heading-gradient, etc.) | `3-components/utilities.css` |
| Estilos específicos de página          | `4-pages/pages.css`             |
| Media queries                          | `5-responsive/responsive.css`   |

---

## 🎓 Buenas Prácticas

### 1. Siempre usar variables, nunca valores literales

```css
/* ✅ */
color: var(--violet);
background: var(--grad-hero);
box-shadow: var(--shadow-glow);

/* ❌ */
color: #7c3aed;
background: linear-gradient(135deg, #0f0c29, #302b63);
```

### 2. Degradados: cuándo y dónde usarlos

```
--grad-hero      → hero, footer, secciones oscuras principales
--grad-accent    → btn-primary, navbar-cta, elementos CTA únicos por sección
--grad-text      → heading principal del hero, máximo 1-2 headings por página
--grad-card      → cards oscuras en secciones con --section-dark
--grad-subtle    → fondos de sección alternos (muy sutil, casi imperceptible)
```

> Regla: no más de 2 degradados visibles simultáneamente en el viewport.
> El degradado de texto (`--grad-text`) cuenta como uno.

### 3. Secciones oscuras con `.section-dark`

```html
<section class="section section-dark">
  <!-- Texto cambia automáticamente a --text-on-dark -->
  <!-- Usar btn-primary y btn-cyan aquí, no btn-secondary -->
</section>
```

### 4. Team cards en móvil

En `responsive.css`, el layout del `.team-card` cambia de horizontal a vertical
(foto arriba centrada, info debajo) para pantallas menores a 768px.

### 5. Orden de importación en `main.css`

```css
/* 1. Google Fonts */
@import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Inter:wght@400;500;600&display=swap');

/* 2. Base */
@import '1-base/variables.css';
@import '1-base/reset.css';
@import '1-base/typography.css';

/* 3. Layout */
@import '2-layout/main-layout.css';
@import '2-layout/navbar.css';
@import '2-layout/hero.css';
@import '2-layout/footer.css';

/* 4. Components */
@import '3-components/buttons.css';
@import '3-components/forms.css';
@import '3-components/cards.css';
@import '3-components/team-card.css';
@import '3-components/alerts.css';
@import '3-components/toast.css';
@import '3-components/modal.css';
@import '3-components/utilities.css';

/* 5. Pages */
@import '4-pages/pages.css';

/* 6. Responsive (siempre al final) */
@import '5-responsive/responsive.css';
```

---

**Última actualización:** 06 Abril 2026
**Versión:** 0.1.0
**Actualización:** Creación CSS