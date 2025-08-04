# Vue.js & Vuex Demo Project

This project is a simple demonstration of a Vue.js application using Vuex for state management. It showcases basic Vuex concepts and how to interact with an external API.

This project was bootstrapped with [Vue CLI](https://cli.vuejs.org/).

## Features

This project demonstrates the following Vuex and Vue concepts:

*   **State Management:** Centralized state management with Vuex.
*   **Mutations:** Synchronous state modifications.
*   **Actions:** Asynchronous operations, such as API calls.
*   **Getters:** Computed properties for the store's state.
*   **Vue Router:** Basic routing with two views (Home and About).
*   **API Integration:** Fetching data from a public API (`https://reqres.in`) using `axios`.
*   **UI Components:** Using Bootstrap for styling and SweetAlert2 for notifications.

## Project Structure

The main application logic is located in the `src` directory:

```
src
├── App.vue           # Main application component
├── assets            # Static assets
├── components
│   └── HelloWorld.vue # A component demonstrating Vuex interactions
├── main.js           # Application entry point
├── router
│   └── router.js     # Vue Router configuration
├── store
│   └── store.js      # Vuex store configuration
└── views
    ├── About.vue     # "About" page component
    └── Home.vue      # "Home" page component
```

## Project Setup

### Prerequisites

*   [Node.js](https://nodejs.org/) (which includes npm)
*   [Yarn](https://yarnpkg.com/) (optional, but recommended)

### Installation

Clone the repository and install the dependencies:

```bash
git clone https://github.com/your-username/vue_vuex_1.git
cd vue_vuex_1
yarn install
```

## Usage

### Compiles and hot-reloads for development

```bash
yarn serve
```

Once the development server is running, you can access the application at `http://localhost:8080`.

### Compiles and minifies for production

```bash
yarn build
```

### Lints and fixes files

```bash
yarn lint
```

## Customize configuration

See [Configuration Reference](https://cli.vuejs.org/config/).
