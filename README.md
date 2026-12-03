# Password Generator

A small browser-based password generator built with vanilla JavaScript, HTML, and CSS. The interface generates a 15-character password using a pool of letters, digits, and special characters.

## Features

- Generate a 15-character password on demand.
- Use uppercase letters, lowercase letters, numbers, and special characters.
- Simple dark-themed interface.
- Runs entirely in the browser with no external dependencies.

## Technology

- HTML5
- CSS3
- JavaScript

## Project structure

```text
.
├── index.html
├── scripts.js
├── styles.css
└── README.md
```

## Run locally

1. Clone the repository:

```bash
git clone https://github.com/RabihMoustapha/pasword-generator.git
cd pasword-generator
```

2. Open `index.html` in a modern browser.

## How it works

The JavaScript builds a character pool and selects characters to construct a password, then updates the page to display the result.

> **Security note:** The current implementation uses JavaScript's `Math.random()`. It is suitable as a learning demo, but it is not a cryptographically secure password generator. Use the Web Crypto API (such as `crypto.getRandomValues()`) before presenting this as a security tool.

## Project focus

A frontend exercise demonstrating JavaScript randomization, string construction, DOM manipulation, and basic UI interaction.
