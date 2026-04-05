---
name: playwright-e2e
description: Guidelines for writing Playwright end-to-end tests. Use when creating, debugging, or reviewing E2E tests to write reliable, maintainable, and fast browser automation tests.
license: MIT
---

# Playwright E2E Testing Guidelines

Guidelines for writing reliable Playwright end-to-end tests that are maintainable, deterministic, and fast.

**Tradeoff:** These guidelines bias toward test reliability over coverage speed. For simple smoke tests, use judgment.

## 1. Use User-Facing Locators

**Find elements the way users find them. Avoid implementation details.**

Prefer locators in this order:
- `getByRole()` - buttons, links, headings, etc. with accessible names
- `getByText()` - visible text content
- `getByLabel()` - form fields by their label
- `getByPlaceholder()` - inputs by placeholder text
- `getByTestId()` - last resort, for elements with no accessible name

Avoid:
- CSS selectors tied to class names or DOM structure (`.btn-primary`, `div > span`)
- XPath expressions
- IDs that are auto-generated or implementation details

```typescript
// Bad
await page.click('.btn-submit-form');
await page.locator('#root > div:nth-child(3) > button').click();

// Good
await page.getByRole('button', { name: 'Submit' }).click();
await page.getByLabel('Email address').fill('user@example.com');
```

## 2. Wait for Conditions, Not Time

**Never use fixed timeouts. Let Playwright's auto-waiting work.**

- Use `expect()` with web-first assertions - they auto-retry until the condition is met.
- Use `waitForResponse()` or `waitForURL()` when you need to wait for network or navigation.
- Never use `page.waitForTimeout()` in production tests.
- If you need a custom wait, use `expect().toPass()` with a retry block.

```typescript
// Bad
await page.waitForTimeout(3000);
await expect(page.locator('.loaded')).toBeVisible();

// Good
await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
await page.waitForURL('**/dashboard');
```

## 3. Isolate Tests

**Each test must run independently. No shared state between tests.**

- Use `beforeEach` for setup, not `beforeAll` with shared mutations.
- Use API calls or direct database setup for test data instead of UI flows.
- Clean up test data after tests or use unique data per run.
- Never depend on test execution order.
- Use `test.describe` to group related tests, not to share state.

```typescript
// Bad - tests depend on each other
test('create user', async ({ page }) => { /* creates user */ });
test('edit user', async ({ page }) => { /* assumes user exists from previous test */ });

// Good - each test is self-contained
test('edit user', async ({ page, request }) => {
  // Setup via API
  await request.post('/api/users', { data: { name: 'Test User' } });
  await page.goto('/users');
  // ... test edit flow
});
```

## 4. Write Assertions That Catch Regressions

**Assert on user-visible outcomes. Be specific enough to catch bugs.**

- Assert on visible text, element state, and URL changes.
- Use `toHaveText()`, `toBeVisible()`, `toHaveURL()`, `toHaveValue()`.
- Avoid asserting on internal state, CSS classes, or DOM structure.
- One clear assertion per behavior. Multiple assertions per test are fine when testing a single flow.

```typescript
// Bad - asserts on implementation details
await expect(page.locator('.success-alert')).toHaveClass(/visible/);

// Good - asserts on what the user sees
await expect(page.getByRole('alert')).toHaveText('Changes saved successfully');
await expect(page).toHaveURL('/settings');
```

## 5. Keep Tests Fast and Focused

**Test one user flow per test. Use API shortcuts for setup.**

- Skip UI login flows - use `storageState` or API auth for authenticated tests.
- Don't repeat UI navigation when an API call achieves the same setup.
- Use `test.slow()` explicitly when a test genuinely needs more time.
- Parallelize with `test.describe.configure({ mode: 'parallel' })` where safe.

```typescript
// Bad - logs in through UI for every test
test('update profile', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill('user@test.com');
  await page.getByLabel('Password').fill('password');
  await page.getByRole('button', { name: 'Sign in' }).click();
  // ... actual test starts here
});

// Good - reuses auth state
test.use({ storageState: 'auth.json' });
test('update profile', async ({ page }) => {
  await page.goto('/profile');
  // ... test starts immediately
});
```

## 6. Structure Tests for Readability

**Tests are documentation. Make the user journey obvious.**

- Use descriptive test names that state the expected behavior.
- Follow Arrange-Act-Assert within each test.
- Extract repeated setup into fixtures, not helper functions with side effects.
- Keep page object models thin - expose actions, not implementation.

```typescript
// Bad
test('test1', async ({ page }) => { /* unclear intent */ });

// Good
test('should show validation error when submitting empty form', async ({ page }) => {
  await page.goto('/contact');
  await page.getByRole('button', { name: 'Send' }).click();
  await expect(page.getByText('Email is required')).toBeVisible();
});
```
