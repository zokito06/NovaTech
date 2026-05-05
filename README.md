# NovaTech — Proyecto Frontend DAW2

## Paleta de colores

| Variable | Valor | Uso |
|----------|-------|-----|
| `--color-primario` | `#7c3aed` | Color principal (morado) |
| `--color-primario-oscuro` | `#5b21b6` | Hover y gradientes |
| `--color-acento` | `#f59e0b` | Botón hero, detalles |

Se eligió morado como color principal para diferenciarlo del azul por defecto de Bootstrap. Las variables están definidas en `:root` y se usan en todos los componentes.

---

## Parte más difícil

La parte más complicada fue el **CSS Grid nativo para los servicios**, ya que hay que combinarlo con Bootstrap sin que entren en conflicto. También costó un poco entender cómo funciona el atributo `data-bs-theme` de Bootstrap 5.3 para el modo oscuro.

---

## Dónde están las animaciones CSS3

Ambas animaciones están en el bloque `<style>` de `index.html`:

- `@keyframes fadeInUp` — línea ~75 aprox. — Hace que el texto del hero aparezca desde abajo al cargar la página.
- Filtros CSS `filter: grayscale()` con `transition` — en la clase `.portfolio-img` — Las imágenes del portfolio están en escala de grises y al pasar el ratón recuperan el color.

---

## Estructura

```
/
├── index.html      → Landing page pública
├── dashboard.html  → Panel de control interno
└── README.md       → Este archivo
```

## Tecnologías

- Bootstrap 5.3.3 (grid, navbar, modal, offcanvas, accordion, tooltip, toast, progress bars)
- CSS3 propio (variables, CSS Grid nativo, animaciones, filtros)
- Bootstrap Icons
- JavaScript vanilla (modo oscuro, modal dinámico, validación de formulario)

## Pagina Web
- https://novatechdaw.netlify.app/
