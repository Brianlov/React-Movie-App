# React Movie App dYŽ

A responsive and modern movie discovery application built as part of a React learning journey. This project was developed by following the excellent [JavaScript Mastery YouTube tutorial](https://youtu.be/dCLhUialKPQ?si=sZZt5sWabcw7pJkP).

## dY" Overview
This app allows users to seamlessly browse, search, and discover movies with a beautiful, fast, and visual user interface. It demonstrates fundamental and modern React concepts, integrating API fetching and utility-first styling.

## dY"  Technologies Used
* **[React 19](https://react.dev/)** - Modern frontend UI library
* **[Vite](https://vitejs.dev/)** - Lightning-fast build tool and dev server
* **[Tailwind CSS 4](https://tailwindcss.com/)** - Utility-first CSS framework for rapid styling
* **[Appwrite](https://appwrite.io/)** - Backend-as-a-service for database and tracking
* **[TMDB API]** - External REST API used for fetching live movie data and posters

## dY" Key Features
* **Live Movie Data:** Fetches real-time trending movies and search results.
* **Modern UI/UX:** Fully responsive design built entirely with Tailwind CSS.
* **Search Functionality:** Dynamic and optimized search filtering using custom React hooks.
* **Component Architecture:** Clean separation of concerns with reusable React components (MovieCards, SearchBars, etc.).
* **State Management:** Efficient use of useState, useEffect, and eact-use hooks.

## dY" Getting Started

To run this project locally:

1. **Clone the repository:**
   \\\ash
   git clone https://github.com/Brianlov/React-Movie-App.git
   cd React-Movie-App
   \\\

2. **Install dependencies:**
   \\\ash
   npm install
   \\\

3. **Set up Environment Variables:**
   Create a \.env.local\ file in the root directory and add your API keys:
   \\\env
   VITE_TMDB_API_KEY=your_tmdb_api_key
   VITE_APPWRITE_PROJECT_ID=your_appwrite_project_id
   VITE_APPWRITE_DATABASE_ID=your_appwrite_database_id
   VITE_APPWRITE_COLLECTION_ID=your_appwrite_collection_id
   \\\

4. **Run the development server:**
   \\\ash
   npm run dev
   \\\
   Then open http://localhost:5173 in your browser.

## dY" Learning Notes
During this build, I explored several core React concepts such as mapping through arrays to render components, handling side-effects with useEffect, conditionally rendering UI states (loading/error/success), and integrating backend services like Appwrite. (See \ppLearning.txt\ for some of my early React component scratchpad notes!).

---
*Developed by Brian Ooi*
