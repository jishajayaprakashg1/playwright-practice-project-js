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
******************************************************************************************************************************************

1. What is Page Object Model (POM) in Playwright?
```
Page Object Model is a design pattern used in automation frameworks where we maintain separate classes for individual application pages.
In POM, we keep:
Locators in page classes.
Page actions in page classes.
Test scenarios in spec files.

: If a login locator changes, I update it in the LoginPage class rather than modifying every test case.
LoginPage.ts
import { Page } from '@playwright/test';

export class LoginPage {
  constructor(private page: Page) {}

  username = this.page.locator('#username');
  password = this.page.locator('#password');
  loginButton = this.page.getByRole('button', {
    name: 'Login'
  });

  async login(user: string, pass: string) {
    await this.username.fill(user);
    await this.password.fill(pass);
    await this.loginButton.click();
  }
}

login.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

test('Login test', async ({ page }) => {
  const loginPage = new LoginPage(page);

  await page.goto('/login');
  await loginPage.login('admin', 'admin123');

  await expect(page).toHaveURL(/dashboard/);
});
```

2. Which one is better:  locator() and getByRole()?
```
I prefer getByRole() because it identifies elements based on how users interact with the application. However, if an element does not have suitable accessible semantics, I use locator() or getByTestId().

// Using locator
await page.locator('#loginButton').click();

// Using getByRole
await page.getByRole('button', {
  name: 'Login'
}).click();
```

3. Auto-waiting
```
is a Playwright feature that automatically waits for an element to become ready before performing an action.

For example, before clicking a button, Playwright checks whether:
The element is visible.
The element is stable.
The element is enabled.
The element receives pointer events.

 Auto-waiting is primarily for actions. For validations, Playwright provides auto-retrying assertions such as expect(locator).toBeVisible().

waitForTimeout() waits for a fixed amount of time, whereas toBeVisible() waits until the expected element becomes visible.
await page.waitForTimeout(5000);   // This waits for exactly five seconds, even if the element loads in one second.

await expect(page.locator('#successMessage')).toBeVisible();
 // This keeps checking whether the element is visible until:
The element becomes visible, or
The assertion timeout expires.

 I prefer web-first assertions because they wait for the actual expected condition instead of waiting for an arbitrary amount of time

```

4. Flaky tests
```
Flaky tests are tests that sometimes pass and sometimes fail without any changes to the application or test code.

I handle flaky tests by identifying the root cause rather than simply increasing retries.

Common reasons for flaky tests:
Improper waits.
Unstable locators.
Network delays.
Test data dependency.
Tests depending on execution order.
Application loading issues.
Multiple tests modifying the same data.

How I handle them:
Use reliable locators such as getByRole().
Avoid hardcoded waits.
Use auto-waiting and web-first assertions.
Maintain independent test cases.
Use unique test data.
Configure retries for diagnosing intermittent failures.
Analyze screenshots, videos, and traces.

export default defineConfig({
  retries: 2,

  use: {
    trace: 'retain-on-failure',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure'
  }
});

npx playwright show-trace trace.zip
```

5. fixtures
```
Fixtures are used to set up and manage the resources required by test cases.

For example:
Browser.
Browser context.
Page.
Authentication.
Test data.
Database connections.

Playwright provides built-in fixtures such as page, browser, context, and request.

Example using a built-in fixture:
import { test, expect } from '@playwright/test';

test('Verify homepage', async ({ page }) => {

  await page.goto('https://example.com');

  await expect(page).toHaveTitle(/Example/);

});

Example of a custom fixture:
import { test as base } from '@playwright/test';

type MyFixtures = {
  appName: string;
};

export const test = base.extend<MyFixtures>({
  appName: async ({}, use) => {
    await use('My Application');
  }
});

import { test } from './fixtures';

test('Verify application', async ({ appName }) => {
  console.log(appName);
});

```

6. How do you execute tests in parallel in Playwright?
```
Playwright supports parallel execution using workers.
Workers are separate processes that execute tests concurrently.
We can configure the number of workers in playwright.config.ts.

import { defineConfig } from '@playwright/test';

export default defineConfig({
  workers: 4,
  fullyParallel: true,

});

Here:
workers: 4 means Playwright can use four worker processes.
fullyParallel: true allows individual tests within test files to run in parallel, subject to test configuration.

npx playwright test --workers=4 //parallel execution
npx playwright test --workers=1 // sequential execution

Before enabling parallel execution, I ensure that test cases are independent and don't share conflicting test data.

Suppose we have 100 independent test cases.
If we configure four workers, Playwright can distribute the tests among those workers and execute them concurrently.
However, execution time depends on test duration, machine resources, and application capacity.
```

7. To handle multiple pages and pop ups
```
Open the main application.
Wait for the popup event.
Click the link that opens a new tab.
Capture the new page object.
Perform actions on the new tab.
Validate the URL or page title.
```

8. How do you handle authentication without logging in for every test?
```
Playwright provides a feature called storage state.
We can authenticate once, save the authentication state, and reuse it across multiple tests.
This avoids repeating the login process for every test.
The storage state can contain:
Cookies.
Local storage.
IndexedDB, when explicitly included.

Step 1: Create an authentication setup file
auth.setup.ts

import { test as setup } from '@playwright/test';

setup('Authenticate user', async ({ page }) => {

  await page.goto('/login');

  await page.getByLabel('Username')
    .fill(process.env.USERNAME!);

  await page.getByLabel('Password')
    .fill(process.env.PASSWORD!);

  await page.getByRole('button', {
    name: 'Login'
  }).click();

  await page.waitForURL('**/dashboard');

  await page.context().storageState({
    path: 'playwright/.auth/user.json'
  });

});

Step 2: Configure authentication in Playwright
playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({

  use: {
    baseURL: 'https://example.com'
  },

  projects: [
    {
      name: 'setup',
      testMatch: /auth\.setup\.ts/
    },

    {
      name: 'chromium',
      use: {
        browserName: 'chromium',
        storageState: 'playwright/.auth/user.json'
      },
      dependencies: ['setup']
    }
  ]

});

Step 3: Execute tests
npx playwright test
```

9. Integrate with CI/CD:
```
Developer pushes the build -> trigger pipeline -> install dependencies -> execute tests -> generate reports and publish results,
```
