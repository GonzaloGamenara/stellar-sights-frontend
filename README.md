# Stellar Sights · Frontend

Explorador de sistemas planetarios reales, con datos del **NASA Exoplanet Archive**.

**[Ver demo](https://stellar-sights.netlify.app/)** · [Backend (proxy)](https://github.com/GonzaloGamenara/stellar-sights-backend)

![Stellar Sights](docs/screenshot.webp)

## Qué hace
- Carga seis sistemas planetarios al azar en cada visita.
- Permite recorrer cada planeta del sistema con sus datos: masa, radio, temperatura, distancia, período orbital y densidad.
- Fondo de estrellas animado, sonido de lanzamiento y control de volumen.
- Español e inglés.
- Responsivo, de escritorio a celular.

## Cómo está hecho
- **HTML, CSS y JavaScript**, sin frameworks.
- Los datos llegan desde un [backend propio en Node.js y Express](https://github.com/GonzaloGamenara/stellar-sights-backend), que consulta la API de la NASA y evita las restricciones de CORS del navegador.

```
Navegador  →  Proxy (Node + Express, Render)  →  NASA Exoplanet Archive (TAP)
```

> El backend corre en un plan gratuito: la primera carga puede tardar 1 o 2 minutos mientras el servidor se despierta.

## Correrlo localmente
Es un sitio estático: serví la carpeta `public/` con cualquier servidor, por ejemplo:

```bash
npx serve public
```

---
Hecho por [Gonzalo Gamenara](https://portafolio-blond-six.vercel.app).
