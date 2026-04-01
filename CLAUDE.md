# ModelTable — 3D Model Showcase

## Proyecto

Visor 3D interactivo de modelos GLB para "Golden Bite Sevilla". Permite inspeccionar un modelo (eclair.glb) con controles de camara, wireframe, auto-rotacion, grid, y un panel GUI (lil-gui) para ajustar materiales e iluminacion en tiempo real.

## Stack

- React 19 + Vite 7
- React Three Fiber + drei (escena 3D)
- GSAP + @gsap/react (animaciones de entrada)
- lil-gui (panel de debug de luces/materiales)
- react-i18next (i18n: es/en)
- lucide-react (iconos)
- CSS Modules + CSS custom properties (sin Tailwind)
- pnpm

## Arquitectura

```
src/
  main.jsx              — Entry point
  App.jsx               — Renderiza ModelShowcase
  pages/
    ModelShowcase.jsx    — Layout principal (sidebar + canvas + debug panel + bottom bar)
    ModelShowcase.module.css
  components/3d/
    ShowcaseScene.jsx    — Canvas R3F, luces, OrbitControls, Environment
    ShowcaseModel.jsx    — Carga GLB con useGLTF, extrae metricas, animacion de entrada
    ShowcaseControls.jsx — Botones de control (wireframe, rotate, grid, reset)
    ShowcaseGUI.jsx      — Panel lil-gui para materiales y luces
  i18n/
    index.js             — Config i18next
    es.json / en.json    — Traducciones
  styles/
    global.css           — Reset + base styles (importa Google Fonts: Inter + Playfair Display)
    variables.css        — CSS custom properties (colores, tipografia, spacing)
public/
  models/eclair.glb      — Modelo 3D principal
```

## Convenciones

- CSS Modules para estilos de componentes (no Tailwind en este proyecto)
- Variables de color en variables.css, tema oscuro (#0A0A0A) para la pagina showcase
- Refs expuestas via forwardRef + useImperativeHandle para comunicacion Scene <-> GUI
- useGSAP() para todas las animaciones (nunca useEffect para animar)
- Intensidad de luces inicia en 0, controlada via GUI

## Comandos

```bash
pnpm dev      # Dev server
pnpm build    # Build produccion
pnpm lint     # ESLint
pnpm preview  # Preview build
```
