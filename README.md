# Movie Hub

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat&logo=express&logoColor=white)
![EJS](https://img.shields.io/badge/EJS-B4CA65?style=flat&logo=ejs&logoColor=black)
![TMDB](https://img.shields.io/badge/TMDB_API-01D277?style=flat&logo=themoviedatabase&logoColor=white)

Movie Hub is a full-stack web application for discovering movies and exploring key details through the TMDB API.

## Overview

Users can search for movies by partial or complete title, browse matching posters and titles, and open a dedicated page for ratings, genres, taglines, and overviews.

## Features

- Search movies by title
- View matching movies in responsive result cards
- Filter incomplete API results
- Explore movie posters and titles
- View ratings, genres, taglines, and summaries
- Navigate using dynamic movie-detail routes
- Responsive desktop and mobile interface
- Server-side rendering with EJS

## Technologies Used

- **Frontend:** HTML5, CSS3, Bootstrap, EJS
- **Backend:** Node.js, Express.js
- **API Integration:** Axios
- **Configuration:** dotenv
- **External API:** The Movie Database (TMDB)
- **Deployment:** Heroku

## How It Works

1. The user enters a movie name on the home page.
2. Express submits the search through Axios.
3. The application queries the TMDB search API.
4. Matching movies are rendered as responsive cards.
5. Selecting a movie opens a dynamic route containing its detailed information.

## Project Structure

```text
Movie_Hub
├── index.js
├── routes
│   ├── movie_search.js
│   └── movieinforoute.js
├── services
│   ├── moviedata.js
│   └── movieinfo.js
├── views
│   ├── layout
│   │   ├── home.ejs
│   │   ├── allresults.ejs
│   │   └── moviefile.ejs
│   └── partials
│       ├── header.ejs
│       └── footer.ejs
├── public/css
│   └── styles.css
├── package.json
└── Procfile
```

## Getting Started

### Prerequisites

- Node.js
- npm
- A TMDB API key

### Installation

```bash
git clone https://github.com/Arihant2001/Movie_Hub.git
cd Movie_Hub
npm install
```

Create a `.env` file in the project root:

```env
API_KEY=your_tmdb_api_key
PORT=3001
```

### Run Locally

```bash
npm run watch
```

Open `http://localhost:3001` in your browser.

## Future Enhancements

- Pagination
- Movie trailers and cast information
- Loading and empty-result states
- Authentication and personal watchlists
- Improved accessibility
