# React Movies

A movie search app built with React and the [TMDB](https://www.themoviedb.org/) API.

## Features

- Search movies by keyword
- Movie grid with poster cards
- Modal with movie details (overview, release date, rating)
- Toast notifications for empty queries and no results
- HTTP error handling

## Tech Stack

- React + TypeScript
- Vite
- Axios
- CSS Modules
- React Hot Toast
- modern-normalize

## Getting Started

```bash
npm install
npm run dev
```

Create a `.env` file in the project root:

```
VITE_TMDB_TOKEN=your_token
```

You can get your token by registering an app on [TMDB](https://www.themoviedb.org/).
