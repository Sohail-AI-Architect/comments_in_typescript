# Comments in TypeScript

Compare inline and block comments with the JavaScript output.

[![CI](https://github.com/Sohail-AI-Architect/comments_in_typescript/actions/workflows/ci.yml/badge.svg)](https://github.com/Sohail-AI-Architect/comments_in_typescript/actions/workflows/ci.yml) ![TypeScript](https://img.shields.io/badge/TypeScript-155e75?style=flat-square) ![Node.js](https://img.shields.io/badge/Node.js-374151?style=flat-square) ![License](https://img.shields.io/badge/license-ISC-166534)

[Check runs](https://github.com/Sohail-AI-Architect/comments_in_typescript/actions) · [Report an issue](https://github.com/Sohail-AI-Architect/comments_in_typescript/issues)

## How it works

The TypeScript source and emitted JavaScript illustrate how notes sit alongside executable code.

## Run locally

Use Node.js 24 and npm.

~~~sh
git clone https://github.com/Sohail-AI-Architect/comments_in_typescript.git
cd comments_in_typescript
npm ci --ignore-scripts
node main.js
~~~

Compare `main.ts` and `main.js` to see which lines execute.

No environment keys are required for this example.

## Verify changes

~~~sh
npm ci --ignore-scripts
node --check main.js
~~~

## 1. Single-line Comments
```ts
// This is a single-line comment
let x = 10;


2. Multi-line Comments
/*
  This is a multi-line comment.
  It can span multiple lines.
*/
let y = 20;


Used for longer explanations or temporarily disabling code.

3. JSDoc Comments
/**
 * Adds two numbers.
 * @param a - First number
 * @param b - Second number
 * @returns Sum of a and b
 */
function add(a: number, b: number): number {
  return a + b;
}


Used to document functions, classes, or APIs. Supports tags like @param, @returns, and @example.

Tips

Use single-line comments for quick notes.

Use multi-line comments for detailed explanations.

Use JSDoc for documenting code so editors and tools can provide better assistance.


I can also make a **super short one-page GitHub README** version under 100 words if you want something minimalistic. Do you want me to do that?
