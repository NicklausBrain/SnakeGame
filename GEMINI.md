# SnakeGame Project Overview

This project is a vanilla JavaScript implementation of the classic Snake Game, developed with an Object-Oriented (OO) paradigm and no external frameworks. It serves as an educational application to demonstrate vanilla JS capabilities and modular design using RequireJS.

## Technology Stack

- **Frontend:** Pure JavaScript (ES5), HTML5, CSS3.
- **Module Management:** [RequireJS](https://requirejs.org/) for asynchronous module loading.
- **Icons:** [Font Awesome](https://fontawesome.com/) (integrated via CSS/webfonts).
- **Server:** [Express](https://expressjs.com/) (Node.js) for local hosting and serving static files.
- **Utility:** Custom prototype extensions (e.g., `Function.prototype.extends`, `Array.prototype.any`).

## Architecture

The project follows a modular, OO architecture with a separation of concerns reminiscent of the Model-View-Presenter (MVP) pattern:

- **Entry Point:** `SnakeGame/index.html` loads `require.js`, which then initializes the application via `SnakeGame/scripts/app.js`.
- **Presenters (`scripts/snakeGame/presenters/`):** Act as the glue between game logic and views (e.g., `GamePresenter`, `MenuPresenter`).
- **Managers (`scripts/snakeGame/managers/`):** Handle high-level game states and entities (e.g., `FoodManager`, `ScoresManager`).
- **Objects (`scripts/snakeGame/objects/`):** Define the core game entities using prototype-based inheritance (e.g., `Snake`, `SnakeUnit`, `Food`).
- **Views (`scripts/snakeGame/views/`):** Manage UI interaction and rendering logic.
- **Representation (`scripts/snakeGame/representation/`):** Handles the visual rendering of game objects.
- **Extensions (`scripts/extensions.js`):** Extends native JavaScript prototypes to provide additional functionality like inheritance and array utilities.

## Building and Running

### Prerequisites
- Node.js and npm installed.

### Setup
1. Navigate to the `SnakeGame/` directory.
2. Install dependencies:
   ```bash
   npm install
   ```

### Running Locally
To start the local Express server:
```bash
npm start
```
The application will be available at `http://localhost:3000`.

Alternatively, the project can be run by opening `SnakeGame/index.html` directly in a browser (Firefox is recommended for file system access if needed).

## Development Conventions

- **Modularization:** All new features or logic should be implemented as RequireJS modules within the `scripts/snakeGame/` directory.
- **Inheritance:** Use the custom `Function.prototype.extends` method found in `extensions.js` for class-like inheritance.
- **Coding Style:** Follow the established OO patterns. Logic should be encapsulated in appropriate Managers or Objects.
- **UI Updates:** UI changes should be managed through `Presenters` and `Views`. HTML templates for views are located in `SnakeGame/views/`.

## Key Files and Directories

- `SnakeGame/app.js`: Local Express server configuration.
- `SnakeGame/scripts/app.js`: RequireJS configuration and app initialization.
- `SnakeGame/scripts/snakeGame/`: Core application logic.
- `SnakeGame/FeaturesList.txt`: Roadmap of planned features and improvements.
- `SnakeGame/styles/style.css`: Main stylesheet for the game.
