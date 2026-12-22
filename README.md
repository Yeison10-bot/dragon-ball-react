# Explorador de personajes de Dragon Ball

Aplicación web en React que lista los personajes de Dragon Ball, permite filtrarlos por género y muestra el detalle de cada uno, con datos de una API pública.

> **English:** A React single-page app that browses Dragon Ball characters from a public API: a card list, filtering by gender, a detail page per character and an "about" page. Built as a React course assignment (April 2025) at Universidad de la Amazonia.

![React](https://img.shields.io/badge/React_19-20232A?style=flat&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-CA4245?style=flat&logo=reactrouter&logoColor=white)
![Material UI](https://img.shields.io/badge/Material_UI-007FFF?style=flat&logo=mui&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)

## Qué hace

- **Inicio:** tarjetas con hasta 60 personajes (imagen, nombre, raza, género, ki y afiliación).
- **Filtro:** lista los personajes según su género.
- **Detalle:** página de cada personaje con su información completa.
- **Acerca de:** página de presentación del autor.
- Página de error para las rutas que no existen y botón para volver arriba.

Los datos se piden en vivo a la [API de Dragon Ball](https://dragonball-api.com) con `fetch`; el proyecto no tiene backend propio.

## Estructura

```text
src/
├── App.jsx                  Rutas con React Router
├── main.jsx                 Punto de entrada
└── components/
    ├── HomePage/            Lista de personajes
    ├── Filter/              Filtro por género
    ├── DetailsPage/         Detalle de un personaje
    ├── CardUser/, CharacterDetails/
    ├── AboutPage/, ErrorPage/
    └── Header/, Navbar/, Footer/, ScrollToTopButton/
```

## Cómo correrlo

Necesita Node.js 20 o superior y conexión a internet (para la API y algunas imágenes de fondo).

```bash
npm install
npm run dev        # http://localhost:5173
```

Otros comandos: `npm run build`, `npm run preview` y `npm run lint`.

## Variables de entorno

No usa ninguna.

## Contexto académico

Entrega de React del curso de desarrollo web de Ingeniería de Sistemas, Universidad de la Amazonia (abril de 2025).

## Autor

**Yeison Rojas** · Ingeniería de Sistemas, Universidad de la Amazonia · [Portafolio](https://yeison.stream) · [LinkedIn](https://www.linkedin.com/in/yeison-rojas-mu%C3%B1oz-032ab2368/) · [GitHub](https://github.com/Yeison10-bot)
