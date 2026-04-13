# CampusX — Frontend

Vue 2 single-page app for CampusX: product listings, user listings, and lost & found, with Vue Router, Vuex (persisted state), Vue Material, and Axios.

---
## Preview
![](screenshots/demoX.gif)

### Screenshots
<img src="screenshots/1.png" width="80%">
<img src="screenshots/2.png" width="80%">
<img src="screenshots/3.png" width="80%">

---
## Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended; Vue CLI 4 works well on current LTS releases)
- npm (bundled with Node)

## Getting started

1. Clone this repository.
2. `npm install` — install dependencies.
3. `npm run serve` — dev server with hot reload. By default the app is served at **http://localhost:8081** (see `vue.config.js`).

Other scripts:

- `npm run build` — production build (output under `dist/`).
- `npm run lint` — ESLint with auto-fix where possible.

See the [Vue CLI configuration reference](https://cli.vuejs.org/config/).

---
## Code overview

### Main dependencies

- [Vue](https://github.com/vuejs/vue) — UI framework
- [Vue Router](https://github.com/vuejs/vue-router) — client-side routing
- [Vuex](https://github.com/vuejs/vuex) — state management ([vuex-persistedstate](https://github.com/robinvdvleuten/vuex-persistedstate) for persistence)
- [Vue Material](https://github.com/vuematerial/vue-material) — Material-style components
- [Axios](https://github.com/axios/axios) — HTTP client
- [Vuelidate](https://github.com/vuelidate/vuelidate) — form validation
- [vue-masonry](https://github.com/shershen08/vue-masonry) — masonry layouts
- [vue-clipboard2](https://github.com/Inndy/vue-clipboard2) — clipboard helpers
- [vue2-transitions](https://github.com/cristijora/vue2-transitions) — transition components

Dev tooling includes [Vue CLI](https://cli.vuejs.org/) (`@vue/cli-service`), Babel, and ESLint.

---
