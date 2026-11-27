# UI Kit — Sistema de Rescate y Adopción Animal

Librería de componentes visuales reutilizables desarrollada con **CSS3 puro** (sin frameworks externos), aplicando variables en `:root`, modelo de cajas (`box-sizing: border-box`), pseudoclases interactivas (`:hover`, `:focus`) y diseño adaptable.

## Archivos del proyecto
- `index.html`: Página de demostración de los componentes del Design System.
- `style.css`: Hoja de estilos principal con variables, componentes y reglas responsive.
- `README.md`: Documentación básica de uso.

## Guía de uso de componentes

### 1. Botones (`.btn`)
Combina la clase base `.btn` con una variante:
- `.btn--primary`: Acción principal (registrar, guardar, postular).
- `.btn--secondary`: Acción secundaria o consulta.
- `.btn--danger`: Acción crítica o reporte de emergencia.

### 2. Formularios
- `.form-group`: Contenedor vertical para etiqueta y campo.
- `.form-label`: Etiqueta del campo.
- `.form-input` y `.form-select`: Campos de texto y selección con bordes, `padding` y efecto visual al recibir foco (`:focus`).

### 3. Tarjetas de animales (`.animal-card`)
Contenedor con sombra (`box-shadow`), bordes redondeados y estructura interna (`.animal-card__header`, `.animal-card__meta`, `.animal-card__desc`, `.animal-card__footer`).

### 4. Badges de urgencia (`.badge`)
Etiquetas de estado:
- `.badge--alta`: Urgencia alta.
- `.badge--media`: Urgencia media.
- `.badge--baja`: Urgencia baja.
- `.badge--info`: Estado informativo.
