Is it possible to paste rendered DOM code of a web page using browser DevTools, to generate an entire UI automation framework for Playwright?

Base control classes
Page Object Models
Component Object Models
Locator strategies
TypeScript interfaces
Generic wrappers for all control types


Rendered DOM -
	document.body.outerHTML
	document.querySelector('main').outerHTML

To see what the UI element exposes
	DevTools Accessibility panel



If you're already using **VS Code + Playwright + TypeScript + GitHub Copilot**, I'd start much simpler than building a full AI-generated framework on day one.

The goal is to create a workflow where AI helps you generate and maintain POMs as you explore the application.

## Step 1: Create a framework skeleton

Create something like:

```text
src/
├── pages/
├── components/
├── controls/
├── locators/
├── interfaces/
├── fixtures/
└── tests/
```

Example:

```text
pages/
  LoginPage.ts
  CustomerPage.ts

components/
  Header.ts
  SideNav.ts

controls/
  BaseControl.ts
  Button.ts
  TextBox.ts
  Dropdown.ts
```

---

## Step 2: Create generic controls once

Example:

```ts
export abstract class BaseControl {
  constructor(
    protected readonly page: Page,
    protected readonly locator: Locator
  ) {}
}
```

```ts
export class Button extends BaseControl {
  async click() {
    await this.locator.click();
  }
}
```

```ts
export class TextBox extends BaseControl {
  async enterText(text: string) {
    await this.locator.fill(text);
  }
}
```

You only write these once.

---

## Step 3: Use Playwright Inspector first

Before involving AI:

```bash
npx playwright codegen https://yourapp.com
```

or

```bash
npx playwright test --debug
```

Playwright is surprisingly good at proposing locators.

It often generates:

```ts
page.getByRole('button', { name: 'Save' })
```

instead of:

```ts
page.locator('.btn-primary')
```

This gives AI better starting material.

---

## Step 4: Capture page information

When you arrive at a page:

### Screenshot

```ts
await page.screenshot({
  path: 'CustomerPage.png',
  fullPage: true
});
```

### DOM

In browser console:

```js
copy(document.body.outerHTML)
```

Paste into a file:

```text
CustomerPage.dom.html
```

### Accessibility

```ts
const snapshot = await page.accessibility.snapshot();

fs.writeFileSync(
  'CustomerPage.accessibility.json',
  JSON.stringify(snapshot, null, 2)
);
```

---

## Step 5: Give Copilot a clear architecture prompt

Create a file:

```text
generate-pom.prompt.md
```

Example:

```text
Generate a Playwright Page Object Model.

Requirements:

- TypeScript
- Playwright
- Use getByRole first
- Use getByLabel second
- Use data-testid third
- Never use nth-child
- Never use generated CSS classes
- Create reusable controls
- Use Button/TextBox wrappers

Input:
- DOM snapshot
- Accessibility snapshot

Output:
- Page Object
- Locator map
- Component extraction suggestions
```

Then paste the DOM below it.

Copilot Chat works much better when it has a structured prompt rather than a vague request.

---

## Step 6: Let AI generate locator candidates

Ask:

```text
Analyze this DOM.

For every interactive element:

- identify the control type
- recommend the best Playwright locator
- provide 2 fallback locators
- assign a confidence score
```

Example output:

```ts
customerName:
  Primary:
    page.getByLabel('Customer Name')

  Fallback:
    page.getByRole('textbox', { name: 'Customer Name' })

  Confidence:
    High
```

This is often more valuable than generating code immediately.

---

## Step 7: Generate the POM

Once the locator analysis looks good:

```text
Generate CustomerPage.ts using the approved locator strategy.
```

Example:

```ts
export class CustomerPage {
  readonly customerName: TextBox;
  readonly saveButton: Button;

  constructor(private readonly page: Page) {
    this.customerName = new TextBox(
      page,
      page.getByLabel('Customer Name')
    );

    this.saveButton = new Button(
      page,
      page.getByRole('button', { name: 'Save' })
    );
  }
}
```

---

## Step 8: Build a reusable "DOM → POM" workflow

After a few pages you'll have a repeatable process:

```text
1. Navigate to page
2. Save screenshot
3. Copy DOM
4. Save accessibility tree
5. Ask AI for locator analysis
6. Review locator choices
7. Generate POM
8. Refactor common elements into components
```

---

## What I'd do in your situation

I would build a small VS Code extension script or Playwright utility that automatically exports:

```text
page-name/
├── screenshot.png
├── dom.html
├── accessibility.json
└── metadata.json
```

for the current page.

Then a single Copilot prompt such as:

```text
Generate:
- POM
- Component Objects
- Locator Map
- TypeScript Interfaces

using the attached page package.
```

That gets you very close to a semi-automated framework-generation pipeline where your main effort shifts from *writing locators* to *reviewing locator recommendations*. That's usually where the biggest time savings appear.
