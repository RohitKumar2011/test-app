# Quiz CLI

An interactive command-line quiz game for learning JavaScript.

## Project Overview

**Quiz CLI** is a Node.js command-line application that presents quiz questions in an interactive terminal interface. It lets the user choose a quiz category, select how many questions to answer, and view results at the end of the round.

The entry point uses ES modules and common Node.js APIs such as `fs/promises`, `path`, and `url`. The code also references custom modules for terminal input handling, quiz logic, and colorized output.

## Features

- Interactive terminal-based quiz experience
- Category selection
- Question count selection
- Immediate question/answer flow
- Results summary at the end of each round
- Replay support after finishing a quiz
- Colorized terminal output

## Setup Instructions

### Prerequisites

- [Node.js](https://nodejs.org/) **18.0.0 or newer**

### Installation

1. Clone the repository.
2. Install dependencies if your local copy includes a package manager setup:
   ```bash
   npm install
   ```
3. Start the app:
   ```bash
   npm start
   ```

### Alternative run command

You can also run the app directly:

```bash
node index.js
```

## Usage Examples

### Start the quiz

```bash
npm start
```

### Example flow

1. Launch the app.
2. Choose a quiz category from the menu.
3. Select how many questions to answer.
4. Enter the number of your chosen answer when prompted.
5. Review your score after the quiz ends.
6. Choose whether to play again.

### Script information

The repository defines these npm scripts in `package.json`:

- `npm start` — runs `node index.js`
- `npm test` — runs Node's built-in test runner (`node --test`)

## File Structure

Current repository contents:

```text
.
├── index.js
├── package.json
└── .DS_Store
```

### File details

- **`index.js`**: Main application entry point. Loads quiz questions, displays the banner, handles category and question selection, and runs the quiz loop.
- **`package.json`**: Project metadata and npm scripts.
- **`.DS_Store`**: macOS system file; not required for the application.

## Relevant Details

### Project metadata

From `package.json`:

- **Name:** `quiz-cli`
- **Version:** `1.0.0`
- **Description:** An interactive command-line quiz game for learning JavaScript
- **Module type:** ES Modules (`"type": "module"`)
- **License:** MIT
- **Supported Node version:** `>=18.0.0`

### Runtime behavior

The application:

- Clears the terminal before showing a banner
- Loads questions from a JSON file at `data/questions.json`
- Uses a `Quiz` class to manage question flow and scoring
- Uses helper functions for terminal input such as:
  - `createInterface()`
  - `select()`
  - `confirm()`
  - `pressEnter()`
- Uses color helpers for success, error, info, and highlighted messages

### Referenced files/modules

The entry point imports the following modules:

- `./src/input.js`
- `./src/quiz.js`
- `./src/colors.js`
- `./data/questions.json`

These files are referenced by the application code, so they are expected to exist for the app to run correctly.

## Notes for Developers

- The app is designed for terminal usage, not a browser.
- Questions are loaded from a JSON file, so you can extend the quiz by editing the data source.
- The codebase appears to be structured for educational use, demonstrating ES modules, async/await, OOP, and array methods.
- If you add or restore the referenced `src/` and `data/` files, make sure their exports and JSON structure match the imports used in `index.js`.

## Contributing

If you expand the project, consider adding:

- More quiz categories
- Timed questions
- Score persistence
- Additional test coverage
- Input validation improvements

## License

This project is licensed under the MIT License.