## Best practice

```
Project directory:

playwright-project/ 
├── tests/ 
│   ├── e2e/              # End-to-end tests 
│   │   ├── auth/ 
│   │   ├── transactions/ 
│   │   └── admin/ 
│   ├── api/              # API tests 
│   ├── visual/           # Visual regression 
│   └── performance/      # Performance tests 
├── pages/                # Page Objects 
│   ├── LoginPage.ts 
│   └── DashboardPage.ts 
├── components/           # Component Objects 
│   ├── HeaderComponent.ts 
│   └── FooterComponent.ts 
├── fixtures/             # Custom fixtures 
│   └── customFixtures.ts 
├── helpers/              # Utility functions 
│   ├── apiHelpers.ts 
│   └── testData.ts 
├── data/                 # Test data 
│   └── users.json 
├── config/               # Environment configs 
│   ├── staging.config.ts 
│   └── prod.config.ts 
└── playwright.config.ts 
```

1. Use reliable locators - Reduce locator failures
```
Recommended locator priority:

getByRole()

getByLabel()

getByPlaceholder()

getByText()

getByTestId()

Use CSS or XPath when appropriate user-facing locators are not available.
```
2. Avoid hard waits - Reduce flaky tests
```
Do not use unnecessary waitForTimeout().

Avoid
await page.waitForTimeout(5000);

Recommended
await expect(locator).toBeVisible();

Playwright automatically waits for actionability checks before performing actions.

Web-first assertions also wait and retry until the expected condition is met or the timeout expires
```

4. Use POM - Maintain reusable code

5. Use fixtures - Manage setup and teardown

6. Independent tests - Avoid test dependencies
```
Every test should be independent of other tests.

For example:

Login test should work independently.

Search test should work independently.

Checkout test should work independently.

Avoid depending on the execution order of test cases.

Playwright provides isolated browser contexts for tests
```
6. Environment variables - Secure configuration
```
Never hardcode credentials, URLs, or sensitive information.

const username = process.env.USERNAME;
const password = process.env.PASSWORD;
const baseURL = process.env.BASE_URL;
```
8. Assertions - Reliable validations, Always verify expected results after performing actions.
9. Parallel execution - Improve execution speed
```
Reduced overall execution time.
Make sure tests are independent before increasing parallelism.

// playwright.config.ts

export default defineConfig({
  workers: 4,
  fullyParallel: true
});
```
9. Retries - Handle transient failures
```
Configure retries to handle occasional infrastructure-related failures.

export default defineConfig({
  retries: 2,
  workers: 4
});
```
    
11. Trace and screenshots - Debug failures
```
export default defineConfig({
  use: {
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
    trace: 'retain-on-failure'
  }
});
```
11. Cross-browser testing - Ensure compatibility
```
This helps identify browser-specific issues

projects: [
  {
    name: 'chromium',
    use: { browserName: 'chromium' }
  },
  {
    name: 'firefox',
    use: { browserName: 'firefox' }
  },
  {
    name: 'webkit',
    use: { browserName: 'webkit' }
  }
]
```
13. Use GIT and CI/CD integration - Automate execution
```
 Maintain automation code in Git.

Execute tests through Jenkins or GitHub Actions.

Generate HTML reports.

Run smoke tests after deployments.

Execute regression suites on scheduled builds.

Publish test results and failure artifacts
```
