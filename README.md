# Movie-Web
DESCRIPTION: The Movie Search App is a feature-rich web application built using React.js, designed to allow users to search for movie information in real time using the Open Movie Database (OMDB) API. This project demonstrates practical skills in integrating third-party APIs, developing responsive user interfaces, and implementing dynamic data fetching using modern JavaScript and React features.

The core functionality of the application revolves around enabling users to enter a movie name in a search bar and retrieving relevant data about the film. This includes the movie’s title, release year, genre, poster, plot summary, and IMDb rating. The goal was to build a lightweight and efficient application that delivers accurate search results while maintaining an intuitive and user-friendly interface.

Development Workflow and Technology Stack Frontend Framework: The application is developed using React.js, which facilitates a component-based architecture and stateful logic through hooks like useState and useEffect.

API Integration: It uses the OMDB API, which provides structured movie data in JSON format. Data is fetched using the fetch() API in JavaScript, and the responses are handled asynchronously using async/await.

Search Functionality: The search input is dynamically tied to state changes in React, allowing for real-time input tracking and results updates. When the user submits a query, the application makes an API call with the encoded search term.

Result Rendering: The response from the API is parsed and mapped to reusable React components, such as individual MovieCard components that display each result with styling and structure.

Error Handling: The app handles cases where no results are found, API request failures, or empty input fields. This ensures a smooth user experience even when unexpected scenarios occur.

Styling: The app is styled using CSS3, and it maintains a clean, modern interface that adapts well across devices (responsive design).

Key Features: Live Movie Search: Users can search for movies in real-time using keywords or titles. The results are fetched directly from the OMDB API.

Display of Movie Details: Each search result displays relevant data such as movie title, release year, genre, poster, and IMDb rating. This provides users with quick insights into the films they're interested in.

Error and Edge Case Handling: If a user enters a non-existent or misspelled title, the app provides a friendly error message, encouraging correction rather than failing silently.

Component-Based Design: Each part of the UI is modular, which improves code readability, reusability, and maintainability.

Responsive Design: The app is optimized to work on multiple screen sizes, offering a consistent experience across mobile phones, tablets, and desktops.

Learning Outcomes and Objectives Achieved The Movie Search App helped in reinforcing several key software development skills. Most notably:

Gained a strong understanding of working with RESTful APIs and handling asynchronous requests.

Improved familiarity with stateful programming using React’s useState and useEffect hooks.

Practiced implementing a clean user interface using modern styling techniques.

Learned how to structure a React project using reusable and composable components.

Understood error boundaries and defensive programming techniques to improve user interaction.

This project also emphasized the importance of code modularity, efficient data handling, and real-time feedback for the user, which are all essential in professional front-end development.

#OUTPUT:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e35b73a4-2ac6-42f8-a5ca-1947122dc690" />
