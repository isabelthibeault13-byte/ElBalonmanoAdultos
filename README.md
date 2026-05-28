# 🤾 Infografía Interactiva: Dinámica y Táctica del Balonmano

> **PWA educativa de archivo único** para la formación técnica en balonmano, dirigida a adultos de 30 a 50 años en contextos de educación superior y formación deportiva profesional.

---

## Descripción

Aplicación web progresiva (PWA) desarrollada en un único archivo `index.html` que ofrece una experiencia de aprendizaje autónomo, interactivo y no lineal sobre los fundamentos tácticos, dinámicos y reglamentarios del balonmano. El diseño adopta un lenguaje visual maduro, con estética de dashboard analítico deportivo y dark mode sofisticado.

---

## Capturas de módulos

| Módulo | Descripción |
|--------|-------------|
| **Hero** | Título, subtítulo pedagógico y métricas rápidas del juego |
| **Hub Bento** | Centro de navegación modular con 8 tarjetas interactivas |
| **Cancha** | SVG interactivo con dimensiones oficiales IHF (40×20 m) y posiciones |
| **Posiciones** | 7 tarjetas con función táctica y atributos clave por posición |
| **Lanzamientos** | 3 técnicas explicadas con lectura táctica aplicada |
| **Portero** | Módulo especializado con estadísticas y 4 roles tácticos |
| **Táctica Colectiva** | 5 jugadas/sistemas con descripción técnica |
| **Autoevaluación** | Quiz de 5 preguntas con retroalimentación inmediata y puntaje |
| **Bibliografía** | 6 fuentes académicas y oficiales (IHF, manuales técnicos) |

---

## Tecnologías utilizadas

| Tecnología | Versión | Uso |
|------------|---------|-----|
| HTML5 semántico | — | Estructura y accesibilidad |
| CSS3 (Vanilla) | — | Estilos, animaciones, variables CSS |
| JavaScript ES6+ | — | Lógica, datos JSON, renderizado dinámico |
| Bootstrap | 5.3.3 (CDN) | Grid responsivo y utilidades |
| Bootstrap Icons | 1.11.3 (CDN) | Iconografía lineal |
| Google Fonts | — | Barlow Condensed · Barlow · JetBrains Mono |

---

## Características técnicas

### PWA (Progressive Web App)
- **Manifest embebido** vía Data URI (`data:application/manifest+json;base64,...`)
- **Service Worker** registrado dinámicamente mediante `Blob` para soporte offline básico
- `theme-color` y `meta viewport` configurados para instalabilidad móvil

### Arquitectura de datos
```
DATA = {
  bento[]       → módulos del hub central
  zones[]       → zonas tácticas de la cancha
  positions[]   → 7 posiciones de juego
  throws[]      → 3 técnicas de lanzamiento
  gk{}          → módulo del portero
  tactics[]     → jugadas colectivas
  quiz[]        → preguntas con opciones y retroalimentación
  sources[]     → bibliografía
}
```
Todos los contenidos están separados en objetos JSON dentro del script e inyectados dinámicamente en el DOM mediante funciones de renderizado dedicadas.

### Accesibilidad (WCAG)
- `aria-label`, `aria-labelledby`, `role` semántico en todos los componentes interactivos
- Navegación completa por teclado con `:focus-visible` visible
- Respeto por `prefers-reduced-motion`
- Contraste de texto validado sobre fondos oscuros
- `aria-live` en el quiz para anunciar retroalimentación

### Animaciones
- Entradas suaves con `opacity` + `translateY` vía `IntersectionObserver`
- Microinteracciones en hover (elevación, glow, cambio de borde)
- Sin animaciones decorativas intrusivas

---

## Estructura del archivo

```
index.html
├── <head>
│   ├── Meta PWA (manifest, theme-color)
│   ├── Google Fonts
│   ├── Bootstrap 5 CSS (CDN)
│   └── <style> — Variables CSS, componentes, responsive
├── <body>
│   ├── .grid-bg          — Textura de fondo animada
│   ├── <nav>             — Barra fija con navegación
│   ├── #hero             — Encabezado principal + métricas
│   ├── #hub              — Bento grid de módulos
│   ├── #cancha           — SVG cancha oficial + zonas
│   ├── #posiciones       — Tarjetas de posiciones
│   ├── #lanzamientos     — Técnicas de lanzamiento
│   ├── #portero          — Módulo especializado GK
│   ├── #tactica          — Jugadas colectivas
│   ├── #evaluacion       — Quiz interactivo
│   ├── #fuentes          — Bibliografía
│   └── <footer>          — Créditos
└── <script>
    ├── DATA {}           — Todos los contenidos en JSON
    ├── renderBento()
    ├── renderCourt()
    ├── renderZoneInfo()
    ├── renderPositions()
    ├── renderThrows()
    ├── renderGK()
    ├── renderTactics()
    ├── renderQuiz() / handleAnswer() / resetQuiz()
    ├── renderSources()
    ├── initScrollObserver()
    └── registerSW()      — Service Worker via Blob
```

---

## Instalación y uso

### Opción 1 — Abrir directamente en el navegador
```bash
# Solo abrí el archivo en cualquier navegador moderno
open index.html
# o arrastralo a la ventana del navegador
```

### Opción 2 — Servidor local (recomendado para PWA completa)
```bash
# Con Python
python -m http.server 8080

# Con Node.js (npx)
npx serve .

# Luego abrí: http://localhost:8080
```

> **Nota:** El Service Worker requiere un servidor HTTP para registrarse correctamente. Abriendo el archivo directamente (`file://`) la funcionalidad offline no estará disponible, pero toda la interfaz educativa funciona sin problemas.

### Instalación como app (PWA)
En Chrome/Edge con servidor activo: menú → *Instalar aplicación*. Disponible en Android e iOS vía "Agregar a pantalla de inicio".

---

## Compatibilidad

| Navegador | Soporte |
|-----------|---------|
| Chrome 90+ | ✅ Completo |
| Firefox 90+ | ✅ Completo |
| Safari 15+ | ✅ Completo |
| Edge 90+ | ✅ Completo |
| Mobile Chrome/Safari | ✅ Responsivo |

---

## Datos reglamentarios utilizados

Todos los datos técnicos están basados en fuentes oficiales:

- **Cancha:** 40 m × 20 m
- **Duración:** 2 tiempos de 30 minutos
- **Jugadores:** 7 por equipo (6 de campo + 1 portero)
- **Control de balón:** Principalmente con las yemas de los dedos
- **Área de portería:** 6 metros (exclusiva del portero)
- **Línea de penal:** 7 metros
- **Línea de tiro libre:** 9 metros (discontinua)

---

## Fuentes y bibliografía

1. International Handball Federation (IHF). (2022). *Rules of the Game — Indoor Handball*. Basilea: IHF.
2. Bayer, C. (1992). *La enseñanza de los juegos deportivos colectivos*. Barcelona: Hispano Europea.
3. Antón García, J.L. (2002). *Balonmano: Táctica grupal ofensiva*. Granada: Grupo Editorial Universitario.
4. Morcillo Losa, J.A. & Martínez López, E.J. (2010). *Manual del preparador de balonmano*. Wanceulen.
5. Ministerio de Educación, Cultura y Deporte de España (2015). *Balonmano: Guía para educadores*.
6. Czerwinski, J. (1993). *El balonmano: Técnica, táctica y entrenamiento*. Barcelona: Paidotribo.

---

## Créditos

**Desarrollado por:** Isabel Thibeault Gutarra

---

*Proyecto educativo sin fines comerciales. Contenido basado en reglamentación oficial IHF y bibliografía académica especializada.*
