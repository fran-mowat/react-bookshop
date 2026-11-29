# React Bookshop
A bookshop application built with React and JavaScript. Browse a collection of books, search by title, save favourites and manage a shopping cart using drag-and-drop functionality.

## Live Demo
[Visit the Bookshop](https://fran-mowat.github.io/react-bookshop/)

## Features
- **Book catalogue:** Browse a collection of books with cover images, authors, publication details and prices.
- **Search:** Filter the book catalogue by title.
- **Favourites:** Add books to a personal favourites list, with duplicate selections prevented.
- **Persistent favourites:** Saves favourite books using browser local storage, retaining selections between sessions.
- **Drag-and-drop shopping cart:** Add books to the cart by dragging them from the catalogue.
- **Price calculation:** Automatically calculates item subtotals and the overall cart total.

## Technologies
- React 18
- JavaScript (ES6+)
- HTML5
- CSS3
- React Hooks (`useState` and `useEffect`)
- Browser Local Storage
- HTML5 Drag and Drop API
- React Testing Library and Jest

## Getting Started

### Prerequisites
- Node.js
- npm

### Installation
Clone the repository:

```bash
git clone https://github.com/fran-mowat/react-bookshop.git
```

Navigate to the project directory:

```bash
cd react-bookshop
```

Install dependencies:

```bash
npm ci
```

### Running Locally
Start the React development server:

```bash
npm start
```

Open your browser and navigate to:

```text
http://localhost:3000/
```

The application will automatically reload when source files are modified.

## Testing
Run the test suite:

```bash
npm test
```

## Production Build
Create an optimised production build:

```bash
npm run build
```

The compiled application will be generated in the `build` directory.
