# Playwright + TypeScript BDD Base Setup

This folder provides a reusable **base structure** for Playwright + TypeScript automation using a BDD-style framework (playwright-bdd).

- Playwright, `@playwright/test`, `playwright-bdd`, and Allure dependencies are already declared in `package.json`.
- Core configuration lives in `playwright.config.ts` and optionally `config/playwright.config.ts`.
- BDD assets:
  - Feature files under `features/`.
  - Step definitions under `steps/`.
- Page Object Model classes under `pages/`.
- Supporting folders: `data-utils/`, `test-data/`, `test-data-excel/`, `types/`, and `Uploadfiles/`.

## Using this base for a new project

1. **Copy the folder**
	- Duplicate the `base setup` folder and rename it to your new project name (for example, `FHLB-NewProject`).

2. **Install dependencies** (if not already installed)
	- From the new project folder, run:
	  - `npm install`

3. **Configure Playwright**
	- Update `playwright.config.ts` (and `config/playwright.config.ts` if you use it) with:
	  - Test directory locations (features/steps mapping for BDD).
	  - Browsers, timeouts, baseURL, reporter configuration (including Allure if needed).

4. **Create your tests**
	- Replace `features/sample.feature` with real feature files.
	- Replace `steps/sample-steps.ts` with your actual Given/When/Then implementations.
	- Add page objects under `pages/`.

5. **Run tests**
	- From the project folder:
	  - `npx playwright test`

6. **Generate Allure report (optional)**
	- After running tests:
	  - `npm run allure:generate`
	  - `npm run allure:open`

You can now version-control this base (for example, push it to GitHub) and use it as a starting point for any future Playwright BDD projects.
