# FARO QA Automation

## Project Overview

This project is a practical introduction to automated end-to-end (E2E) testing using Playwright and TypeScript.

The goal is to learn how to create, execute, and maintain automated browser tests for web applications.

## Technologies Used

- **Playwright** – Browser automation and end-to-end testing
- **TypeScript** – Programming language
- **Node.js** – JavaScript runtime
- **Git & GitHub** – Version control and project management

## Project Structure

```text
FARO_QA_Automation/
├── .github/
│   └── workflows/
│       └── playwright.yml
├── tests/
│   └── example.spec.ts
├── .gitignore
├── package.json
├── package-lock.json
├── playwright.config.ts
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/93sur/-FARO_QA_Automation.git
cd -FARO_QA_Automation
```

Install dependencies:

```bash
npm install
```

Install Playwright browsers:

```bash
npx playwright install
```

## Running Tests

Run all tests:

```bash
npx playwright test
```

Run tests in headed mode (visible browser):

```bash
npx playwright test --headed
```

View the HTML test report:

```bash
npx playwright show-report
```

## Current Test Coverage

The initial tests check:

- Page title validation
- Navigation using accessible link roles
- Visibility of the Installation heading

Tests are configured to run across Chromium, Firefox, and WebKit.

## Project Status

This project is under development as part of my learning journey in QA automation and end-to-end testing.