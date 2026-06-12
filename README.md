# MediarFam — Centro de Mediación Familiar

Landing page de **MediarFam**, el centro de mediación familiar de **Legalfam**. Presenta de forma seria, moderna y elegante en qué consiste la mediación familiar, sus beneficios frente a un juicio, las materias mediables y el proceso paso a paso.

## ✨ Características

- **Página única autocontenida** (HTML + CSS + JS en un solo archivo, sin dependencias de build).
- **Video de portada** a pantalla completa, en bucle y con autoplay, sobre fondo navy de la marca.
- **Identidad Legalfam**: paleta navy + dorado, tipografías *Fraunces* (títulos) e *Inter* (texto), logo MediarFam integrado.
- **Animaciones modernas**: aparición al hacer scroll, contador animado, barra de progreso, línea de tiempo que se dibuja, scrollspy en el menú y micro-interacciones.
- **Imágenes** relacionadas con mediación y familia, con animación de recorte (clip-reveal).
- **Responsive** y con soporte de `prefers-reduced-motion` (accesibilidad).

## 📁 Estructura

```
MediarFam/
├─ index.html              # La página completa
├─ logo-mediarfam.png      # Logo / favicon
├─ README.md
├─ .gitignore
└─ img/
   ├─ portada.mp4          # Video de fondo del hero
   ├─ familia-feliz.jpg    # Sección "¿Qué es?"
   ├─ familia-atardecer.jpg# Póster del video + franja de acompañamiento
   └─ sesion-mediacion.jpg # Sección "Proceso"
```

## 🚀 Uso

Al ser un sitio estático, basta con abrir `index.html` en el navegador (doble clic) o servirlo desde cualquier hosting estático.

Para previsualizarlo con un servidor local:

```bash
# Python 3
python -m http.server 8000
# luego abre http://localhost:8000
```

> Nota: el video de portada se reproduce automáticamente; algunos navegadores requieren servir el sitio por HTTP (o un primer gesto del usuario) para iniciar el autoplay.

## 📝 Contenido

La información sobre mediación familiar se basa en la normativa chilena (pensiones de alimentos, cuidado personal, relación directa y regular, materias mediables, duración y término del proceso).

## 🏛️ Créditos

- Desarrollo y diseño: equipo **Legalfam**.
- Fotografías: [Unsplash](https://unsplash.com) (uso libre).

---

© 2026 MediarFam · Legalfam. Todos los derechos reservados.
