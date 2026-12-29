<img align="right" src="./src/app/icon.svg" width="64" alt="" />

# Jacobo Taboada Esteban · Portfolio

**[Visit the portfolio ↗](https://jacobo-taboada-portfolio.vercel.app/)** · Español / English

Each project is a drink on a bar shelf. Pick a glass to explore the project, or open the menu to browse the full collection. I built both views in Next.js and TypeScript, with custom SVG illustrations.

[![CI](https://github.com/Jacobotaboadaesteban/jacobo-taboada-portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/Jacobotaboadaesteban/jacobo-taboada-portfolio/actions/workflows/ci.yml)

## Cómo funciona la barra

| Parte | Código |
| --- | --- |
| Las copas | [Ilustraciones de la estantería en SVG](./src/components/bar-art.tsx) |
| La interacción | [Barra, carta y fichas de los proyectos](./src/components/portfolio.tsx) |
| El contenido | [Datos de cada proyecto y textos en ambos idiomas](./src/data/portfolio.ts) |

## Tecnologías

- Next.js con App Router, React y TypeScript.
- Tailwind CSS y estilos propios.
- Framer Motion para las animaciones.
- Fuentes Barlow Condensed y DM Sans servidas localmente.
- Ilustraciones originales en SVG y CSS.

No necesita backend ni variables de entorno.

## Ejecutar en local

Requiere Node.js 20.9 o posterior y npm.

```bash
npm ci
npm run dev
```

Abre <http://localhost:3000>. Para comprobar el build de producción:

```bash
npm run typecheck
npm run build
npm start
```

## Secciones

- **Inicio:** presentación, foto y enlaces a proyectos y contacto.
- **Habilidades:** cinta animada con controles de pausa y soporte para movimiento reducido.
- **La historia:** perfil, trayectoria, formación y herramientas.
- **El bar:** estantería interactiva y carta con siete proyectos, seis de ellos en la estantería. Las fichas incluyen cuatro pestañas: resumen, preparación, resultados y tecnología.
- **Contacto:** correo, teléfono, LinkedIn y ubicación.
- Selector de idioma español / inglés y diseño adaptable a móvil y escritorio.

## Proyectos

- **[FaceID-Desk](https://github.com/Jacobotaboadaesteban/FaceID-Desk-GitHub)** · prototipo académico de verificación facial 1:1 con webcam y detección básica de parpadeo.
- **[Pulso](https://github.com/Jacobotaboadaesteban/pulso)** · dashboard personal full stack para finanzas, gimnasio, agenda y objetivos semanales. Novedad destacada con demo local y datos ficticios.
- **Mario Bros (fuera de carta):** juego de plataformas hecho con Python y Pyxel, conservado como proyecto anterior.
- **TeesForKindness:** tienda web colaborativa; enlaza al repositorio original del equipo.
- **[Survival Analysis](https://github.com/Jacobotaboadaesteban/lab2-survival-analysis)** · análisis de datos de pacientes pediátricos con PCA, K-means y métodos de supervivencia.
- **MemorIA:** producto de salud digital en desarrollo.
- **HPE Project:** análisis de tráfico de red y herramientas MCP; repositorio próximamente.

Los proyectos incluyen su estado actual en la web. FaceID-Desk se presenta como prototipo académico y no como sistema de seguridad de producción.

## Editar contenido

Para actualizar una ficha, edita sus textos en español e inglés en [portfolio.ts](./src/data/portfolio.ts). Los estilos generales están en [globals.css](./src/app/globals.css).

La foto del portfolio se sirve desde `public/images/jacobo.jpg`. Las referencias visuales de `design-references/` se conservan localmente y no se incluyen en el repositorio.

## Despliegue

El proyecto está preparado para Vercel. Importa el repositorio de GitHub como proyecto Next.js; no hacen falta variables de entorno. Al conectar la rama `main`, Vercel podrá desplegar automáticamente cada cambio enviado a esa rama.
