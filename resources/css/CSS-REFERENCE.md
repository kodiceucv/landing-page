# 📚 Guía de Referencia — Kodice Landing (Tailwind v4 + Blade)

> Documentación de estilos, tokens de diseño y arquitectura del proyecto.
> Tipografía: **Space Grotesk** (headings) + **Inter** (body) — Google Fonts
> Paleta: **Violeta eléctrico + Cyan** | Secciones oscuras fijas (no es dark mode de usuario)
> Stack: **Tailwind CSS v4** (tokens vía `@theme` en CSS) + **componentes Blade** (Laravel)

---

## 📁 Estructura de Archivos

```
resources/
├── css/
│   └── app.css                  # @theme con tokens + utilities custom (gradientes) + @layer base
│
└── views/
    └── components/
        ├── layout/
        │   ├── navbar.blade.php
        │   ├── hero.blade.php
        │   └── footer.blade.php
        │
        ├── ui/
        │   ├── section.blade.php    # variant: light | dark | alt (reemplaza .section-dark/.section-alt)
        │   ├── button.blade.php     # variant: primary | secondary | cyan | dark | ghost
        │   ├── card.blade.php       # variant: default | dark | accent
        │   ├── team-card.blade.php
        │   ├── alert.blade.php      # variant: info | success | warning | danger
        │   └── modal.blade.php
        │
        └── forms/
            ├── input.blade.php
            └── select.blade.php
```

> **Regla de crecimiento:** si un componente Blade supera ~80-100 líneas o acumula
> demasiadas variantes condicionales, dividirlo en sub-componentes (ej. `card-header`,
> `card-body`, `card-footer` como slots nombrados en vez de un solo archivo).

---

## 🎨 Tokens de Diseño (`resources/css/app.css` → `@theme`)

> En Tailwind v4 los tokens se declaran en CSS con `@theme`, no en `tailwind.config.js`.
> El namespace del nombre (`--color-*`, `--font-*`, `--spacing-*`, `--radius-*`, `--shadow-*`)
> determina qué utilities genera Tailwind automáticamente (`bg-violet`, `p-lg`, `rounded-xl`...).

### Tipografía

```css
--font-heading: "Space Grotesk", sans-serif;
--font-body: "Inter", sans-serif;
```

> Clases generadas: `font-heading`, `font-body`.
> Importar Google Fonts en el `<head>` del layout principal (no vía `@import` en CSS,
> para evitar bloqueo de render).

> **Nota de nomenclatura:** se evita repetir el namespace en el nombre del token
> (ej. `--color-bg-primary` → generaría `bg-bg-primary`, redundante). En su lugar,
> se usa nomenclatura por **rol visual** (metáfora papel/tinta/líneas), ya que un
> mismo color puede acabar usándose en `bg-`, `text-` o `border-` según el caso —
> nombrarlo por su uso original ya no aplica en este sistema.

### Colores Base

| Token (`@theme`)        | Valor    | Clase Tailwind generada | Uso                                  |
| ------------------------ | -------- | -------------------------- | --------------------------------------- |
| `--color-canvas`        | #f8f7ff  | `bg-canvas`                | Fondo general (tinte violeta sutil)    |
| `--color-canvas-alt`    | #f0effe  | `bg-canvas-alt`            | Secciones alternas                     |
| `--color-surface`       | #ffffff  | `bg-surface`               | Cards, modales, navbar                 |
| `--color-line`          | #ddd8f8  | `border-line`              | Inputs, divisores                      |
| `--color-line-dark`     | #3b2f6e  | `border-line-dark`         | Bordes sobre fondos oscuros             |

### Colores de Texto

| Token                  | Valor    | Clase generada     | Uso                             |
| ------------------------ | -------- | --------------------- | -------------------------------- |
| `--color-ink`          | #13111f  | `text-ink`            | Headings, texto principal       |
| `--color-ink-soft`     | #3d3660  | `text-ink-soft`       | Párrafos, subtítulos            |
| `--color-muted`        | #7c6faa  | `text-muted`          | Labels, placeholders, metadatos |
| `--color-inverse`      | #e9e4ff  | `text-inverse`        | Texto sobre fondos oscuros/navy |
| `--color-on-accent`    | #ffffff  | `text-on-accent`      | Texto sobre botones de acento   |

### Acento — Violeta

| Token                  | Valor    | Clase generada       | Uso                                   |
| ------------------------ | -------- | ---------------------- | --------------------------------------- |
| `--color-violet`        | #7c3aed  | `bg-violet` / `text-violet` | Acento principal, CTAs            |
| `--color-violet-light`  | #a78bfa  | `text-violet-light`   | Hover, highlights sobre oscuro        |
| `--color-violet-dark`   | #5b21b6  | `bg-violet-dark`      | Pressed, énfasis fuerte                |
| `--color-violet-soft`   | #ede9fe  | `bg-violet-soft`      | Fondos sutiles, badges, chips           |

### Contraste — Cyan

| Token                | Valor    | Clase generada     | Uso                                      |
| ---------------------- | -------- | -------------------- | ------------------------------------------ |
| `--color-cyan`        | #06b6d4  | `text-cyan` / `border-cyan` | Contraste, links, highlights secundarios |
| `--color-cyan-light`  | #22d3ee  | `text-cyan-light`   | Hover sobre fondos oscuros                |
| `--color-cyan-dark`   | #0891b2  | `border-cyan-dark`  | Énfasis, bordes activos                    |
| `--color-cyan-soft`   | #e0f9ff  | `bg-cyan-soft`      | Fondos sutiles en modo claro                |

### Fondos Oscuros (secciones fijas, no dark mode de usuario)

| Token                | Valor    | Clase generada    | Uso                                |
| ---------------------- | -------- | ------------------- | ------------------------------------ |
| `--color-dark-base`  | #0f0c29  | `bg-dark-base`     | Fondo más oscuro (hero, footer)    |
| `--color-dark-mid`    | #302b63  | `bg-dark-mid`      | Variante media de secciones oscuras |
| `--color-dark-card`   | #1e1a35  | `bg-dark-card`     | Cards y superficies sobre oscuro    |
| `--color-dark-soft`   | #13111f  | `bg-dark-soft`     | Secciones oscuras suaves            |

> **Nota arquitectónica:** estas variantes ya no se aplican con una clase `.section-dark`
> en CSS — se manejan en el componente `<x-ui.section variant="dark">`, que decide en
> PHP qué combinación de utilities aplicar. Ver sección "Componentes" más abajo.

### Degradados (utilities custom — no son tokens nativos de `@theme`)

| Clase (`@layer utilities`) | Valor                                              | Uso                                   |
| ---------------------------- | --------------------------------------------------- | ---------------------------------------- |
| `.bg-grad-hero`              | linear-gradient(135deg, #0f0c29, #302b63, #24243e) | Fondo del hero y footer                 |
| `.bg-grad-accent`            | linear-gradient(90deg, #7c3aed, #06b6d4)           | Botón primario, highlights               |
| `.bg-grad-accent-hover`      | linear-gradient(90deg, #5b21b6, #0891b2)           | Hover del botón primario                 |
| `.heading-gradient`          | linear-gradient(90deg, #a78bfa, #22d3ee) + clip text | Texto de heading con degradado          |
| `.bg-grad-card`              | linear-gradient(135deg, #1e1a35, #2d2657)          | Cards oscuras con profundidad             |
| `.bg-grad-subtle`            | linear-gradient(135deg, #f8f7ff, #ede9fe)          | Fondo sutil en secciones claras           |

> **Regla (sin cambios):** no más de 2 degradados visibles simultáneamente en el viewport.
> `.heading-gradient` cuenta como uno. Máximo 1-2 headings con degradado por página.

### Estados

| Token                    | Valor    | Clase generada      |
| -------------------------- | -------- | ---------------------- |
| `--color-success`        | #4caf50  | `text-success`        |
| `--color-success-bg`     | #e8f5e8  | `bg-success-bg`       |
| `--color-success-dark`   | #2e7d32  | `text-success-dark`   |
| `--color-warning`        | #ff9800  | `text-warning`        |
| `--color-warning-bg`     | #fff3e0  | `bg-warning-bg`       |
| `--color-warning-dark`   | #e65100  | `text-warning-dark`   |
| `--color-danger`         | #f44336  | `text-danger`         |
| `--color-danger-bg`      | #ffebee  | `bg-danger-bg`        |
| `--color-danger-dark`    | #c62828  | `text-danger-dark`    |
| `--color-info`           | #06b6d4  | `text-info`           |
| `--color-info-bg`        | #e0f9ff  | `bg-info-bg`          |
| `--color-info-dark`      | #0891b2  | `text-info-dark`      |

### Espaciado (escala 4px)

| Token            | Valor | Clase generada (ej. padding) |
| ------------------ | ----- | ------------------------------- |
| `--spacing-xs`    | 4px   | `p-xs`                          |
| `--spacing-sm`    | 8px   | `p-sm`                          |
| `--spacing-md`    | 16px  | `p-md`                          |
| `--spacing-lg`    | 24px  | `p-lg`                          |
| `--spacing-xl`    | 40px  | `p-xl`                          |
| `--spacing-2xl`   | 64px  | `p-2xl`                         |
| `--spacing-navbar`| 64px  | `h-navbar`, `pt-navbar`          |

### Tamaños de Fuente

| Token                | Valor | Clase generada   | Uso típico               |
| ----------------------- | ----- | ------------------ | --------------------------- |
| `--font-size-xs`       | 12px  | `text-xs`         | Labels pequeños            |
| `--font-size-sm`       | 14px  | `text-sm`         | Texto secundario, muted    |
| `--font-size-base`     | 16px  | `text-base`       | Cuerpo de texto             |
| `--font-size-md`       | 18px  | `text-md`         | Párrafos destacados         |
| `--font-size-lg`       | 22px  | `text-lg`         | Subtítulos                  |
| `--font-size-xl`       | 28px  | `text-xl`         | Títulos de sección          |
| `--font-size-2xl`      | 40px  | `text-2xl`        | Heading principal hero      |

### Radios

| Token             | Valor  | Clase generada  | Uso                         |
| ------------------- | ------ | ----------------- | ------------------------------ |
| `--radius-sm`      | 4px    | `rounded-sm`      | Inputs, badges                |
| `--radius-md`      | 8px    | `rounded-md`      | Cards, botones                 |
| `--radius-lg`      | 16px   | `rounded-lg`      | Cards grandes, modales         |
| `--radius-xl`      | 24px   | `rounded-xl`      | Team cards (borde externo)     |
| `--radius-full`    | 9999px | `rounded-full`    | Pills, avatares                 |

### Sombras

| Token            | Valor                              | Clase generada  | Uso                  |
| ------------------ | ------------------------------------ | ----------------- | ------------------------ |
| `--shadow-sm`     | 0 1px 3px rgba(124,58,237,0.08)     | `shadow-sm`       | Cards sutiles            |
| `--shadow-md`     | 0 4px 16px rgba(124,58,237,0.15)    | `shadow-md`       | Cards hover, navbar      |
| `--shadow-lg`     | 0 8px 32px rgba(124,58,237,0.22)    | `shadow-lg`       | Modales                   |
| `--shadow-glow`   | 0 0 24px rgba(124,58,237,0.35)      | `shadow-glow`     | Botón primario hover      |

### Dimensiones de Layout

| Token              | Valor  | Uso                                                |
| --------------------- | ------ | ----------------------------------------------------- |
| `--spacing-navbar`   | 64px   | Altura navbar (`h-navbar`)                            |
| `--container-max`    | 1200px | Sin clase generada — usar `<x-ui.container>` o inline |
| `--container-md`     | 800px  | Idem, variante angosta                                  |

---

## 🧱 Capas CSS (`app.css`)

Tailwind v4 organiza el CSS en **cascade layers** nativas con nombres predefinidos
(`base`, `components`, `utilities`), que controlan prioridad sin depender del orden
de escritura ni de especificidad de selectores.

| Capa            | Contenido en este proyecto                                              |
| ----------------- | --------------------------------------------------------------------------- |
| `base`           | Reset (`*`, `body`, `h1-h6`, `a`, `img`) — equivalente a `reset.css` + `typography.css` |
| `components`     | **Solo** clases que JavaScript construye/togglea dinámicamente (ver regla abajo) |
| `utilities`      | Degradados (`bg-grad-*`, `.heading-gradient`) y cualquier utility custom    |

### Regla para decidir `@layer components` vs. Blade + utilities

- Si la clase la aplica **Blade/PHP** al renderizar (`<x-ui.button variant="primary">`) →
  usar utilities de Tailwind directo en el componente, **sin** `@layer components`.
- Si la clase la construye **JavaScript en runtime** concatenando strings
  (ej. `` `toast-${type}` ``) o se togglea por JS sin pasar por Blade (ej. scroll listener,
  `classList.add('open')`) → Tailwind no puede detectarla en el código fuente, así que
  necesita una clase fija definida en `@layer components`.

**Casos confirmados que van en `@layer components`:**
- `.toast` / `.toast-info` / `.toast-success` / `.toast-warning` / `.toast-danger`
  (JS arma el className dinámicamente).
- `.navbar.scrolled` (clase togglada por scroll listener en JS vanilla).
- `.modal-overlay.open` (solo si el modal se maneja con JS vanilla en vez de Alpine.js;
  con Alpine y `x-show` este caso desaparece).

**Todo lo demás** (botones, cards, team-card, alerts, forms, navbar base, hero, footer)
se implementa como componente Blade con utilities de Tailwind en el template, sin
necesidad de `@layer components`.

---

## 🧩 Componentes Blade — Mapeo desde el sistema CSS original

### Layout

| Antes (clase CSS)         | Ahora (componente Blade)                          |
| --------------------------- | ---------------------------------------------------- |
| `.container` / `.container-md` | `<x-ui.container>` / `<x-ui.container md>`        |
| `.section` / `.section-dark` / `.section-alt` | `<x-ui.section variant="light\|dark\|alt">` |
| `.grid-2` / `.grid-3`        | Utilities directas: `grid grid-cols-2 md:grid-cols-1 gap-xl` |

### Navbar (`layout/navbar.blade.php`)

| Antes                  | Ahora                                                                |
| ------------------------- | ------------------------------------------------------------------------ |
| `.navbar`                | Utilities en el componente: `fixed top-0 w-full bg-surface border-b border-line z-50` |
| `.navbar.scrolled`       | **`@layer components`** — clase fija togglada por JS (ver regla arriba) |
| `.navbar-brand`          | `class="font-heading font-bold text-lg heading-gradient"`                |
| `.navbar-link.active`    | Condicional en Blade: `class="{{ request()->routeIs('home') ? 'text-violet border-b-2 border-violet' : '' }}"` |
| `.navbar-cta`            | Reusa `<x-ui.button variant="primary" pill>`                              |

### Hero / Footer

Sin cambios de fondo, solo se vuelven `<x-layout.hero>` / `<x-layout.footer>` con
utilities + `bg-grad-hero` directo en el template.

### Botones (`ui/button.blade.php`)

| Antes            | Ahora (prop `variant`)                                          |
| ------------------- | -------------------------------------------------------------------- |
| `.btn-primary`     | `variant="primary"` → `bg-grad-accent text-on-accent hover:bg-grad-accent-hover hover:shadow-glow` |
| `.btn-secondary`   | `variant="secondary"` → `border-2 border-violet text-violet hover:bg-violet hover:text-white` |
| `.btn-cyan`        | `variant="cyan"`                                                     |
| `.btn-ghost`       | `variant="ghost"`                                                     |
| `.btn-lg` / `.btn-sm` | Prop adicional `size="lg\|sm"`                                     |

### Cards (`ui/card.blade.php`) y Team Cards (`ui/team-card.blade.php`)

Slots nombrados (`icon`, `title`, `body`, `footer`) en vez de sub-clases (`.card-header`,
`.card-body`). Variantes (`default`, `dark`, `accent`) vía prop `variant`, igual que botones.

### Alertas (`ui/alert.blade.php`) y Modal (`ui/modal.blade.php`)

Alert: prop `variant` (`info|success|warning|danger`), sin JS — puro Blade + utilities.
Modal: si se usa **Alpine.js** (incluido en Laravel), `x-show`/`x-transition` reemplaza
`.modal-overlay.open` sin necesitar `@layer components`.

### Toast

Ver sección "Capas CSS" — único componente cuya clase vive en CSS (`@layer components`)
porque el trigger es JS vanilla con `type` dinámico. El HTML/estructura puede o no
pasar por un partial Blade (`@include('partials.toast-template')`), pero el *estilo*
no se mueve de `app.css`.

---

## 🎓 Buenas Prácticas (actualizadas)

### 1. Siempre usar tokens de `@theme`, nunca valores literales

```blade
{{-- ✅ --}}
<div class="bg-violet shadow-glow">

{{-- ❌ --}}
<div style="background:#7c3aed; box-shadow:0 0 24px rgba(124,58,237,.35)">
```

### 2. Degradados: cuándo y dónde usarlos (sin cambios de regla)

```
bg-grad-hero      → hero, footer, secciones oscuras principales
bg-grad-accent    → btn-primary, navbar-cta, elementos CTA únicos por sección
heading-gradient  → heading principal del hero, máximo 1-2 headings por página
bg-grad-card      → cards oscuras en secciones con variant="dark"
bg-grad-subtle    → fondos de sección alternos (variant="alt")
```

> Regla: no más de 2 degradados visibles simultáneamente en el viewport.

### 3. Secciones oscuras vía componente, no clase global

```blade
<x-ui.section variant="dark">
  {{-- texto cambia automáticamente a text-inverse dentro del componente --}}
  {{-- usar variant="primary"/"cyan" en botones aquí, no "secondary" --}}
</x-ui.section>
```

### 4. Team cards en móvil

Responsive vía utilities directas en el componente (`flex-col md:flex-row`,
`mx-auto md:mx-0` en la foto), sin media queries manuales separadas.

### 5. JS dinámico → siempre `@layer components`, nunca utilities armadas en runtime

```js
// ✅ clase fija definida en CSS
toast.className = `toast toast-${type}`;

// ❌ Tailwind no puede generar esto si se arma en runtime
toast.className = `fixed bg-${type === 'success' ? 'success-bg' : 'danger-bg'} ...`;
```

---

**Última actualización:** 26 Junio 2026
**Versión:** 0.1.0
**Actualización:** Migración de CSS puro a Tailwind v4 (`@theme`) + componentes Blade
