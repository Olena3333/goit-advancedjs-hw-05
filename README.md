# goit-advancedjs-hw-05

## Homework. Introduction to TypeScript

**Author:** Olena Solonikova

This project demonstrates the basic setup of a TypeScript development environment. TypeScript files from the `src` folder are compiled into JavaScript files inside the `dist` folder and can be run in the browser using a local development server.

The application contains a simple example: after clicking the **Concat!** button, the entered text is combined with the string `"hello!"`, and the result is displayed in the browser console.

## Technologies Used

- TypeScript
- @web/dev-server
- Node.js
- npm

## Project Structure

```text
.
├── index.html
├── tsconfig.json
├── src
│   ├── index.ts
│   └── concatenation.ts
└── dist
```

- **index.html** — main page of the application.
- **tsconfig.json** — TypeScript compiler configuration.
- **src/** — source TypeScript files.
- **dist/** — generated JavaScript files and source maps.

## Installation

Install all required dependencies:

```bash
npm install
```

## Compile TypeScript

Compile TypeScript files manually:

```bash
npx tsc
```

Or start watch mode to automatically recompile files after changes:

```bash
npx tsc --watch
```

## Run the Project

Start the local development server:

```bash
npm start
```

After запуску відкрийте браузер і перейдіть за адресою, яку покаже термінал.

## Source Maps and Debugging

The project uses source maps, which makes debugging much easier. After compilation, TypeScript creates `.map` files alongside the generated JavaScript files.

This allows browser developer tools to connect the running JavaScript code with the original TypeScript source. You can open DevTools, navigate to the **Sources** tab, set breakpoints directly in `.ts` files, and debug the application step by step.
