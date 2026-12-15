# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: e2e-tests/repo-test.spec.ts >> create a new repository
- Location: tests/e2e-tests/repo-test.spec.ts:26:1

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByText('Your repository "ogtester85-ai/repo-734" was successfully deleted.')
Expected: visible
Timeout: 5000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByText('Your repository "ogtester85-ai/repo-734" was successfully deleted.') with timeout 5000ms
  - waiting for getByText('Your repository "ogtester85-ai/repo-734" was successfully deleted.')

```

```yaml
- link "Skip to content":
  - /url: "#start-of-content"
- banner
- main:
  - heading "Confirm access" [level=1]
  - img "@ogtester85-ai"
  - paragraph:
    - text: Signed in as
    - strong: "@ogtester85-ai"
  - text: Enter the verification code
  - textbox "Enter the verification code":
    - /placeholder: XXXXXX
  - button "Verify"
  - heading "Having problems?" [level=2]
  - list "Having problems?":
    - listitem:
      - button "Send a code via email"
  - paragraph:
    - strong: "Tip:"
    - text: You are entering
    - link "sudo mode":
      - /url: https://docs.github.com/articles/sudo-mode
    - text: . After you've performed a sudo-protected action, you'll only be asked to re-authenticate again after a few hours of inactivity.
- contentinfo:
  - list:
    - listitem:
      - link "Terms":
        - /url: https://docs.github.com/site-policy/github-terms/github-terms-of-service
    - listitem:
      - link "Privacy":
        - /url: https://docs.github.com/site-policy/privacy-policies/github-privacy-statement
    - listitem:
      - link "Docs":
        - /url: https://docs.github.com
    - listitem:
      - link "Contact GitHub Support":
        - /url: https://support.github.com
    - listitem:
      - button "Manage cookies"
    - listitem:
      - button "Do not share my personal information"
```

# Test source

```ts
  1  | import {test,expect} from '@playwright/test'
  2  | import {repoPage} from '../../pages/repo-page'
  3  | import { loginPage } from '../../pages/loginPage'
  4  | 
  5  | const name = 'repo-'+Math.floor(Math.random()*1000)
  6  | 
  7  | test.afterAll("deleteRepo",async({browser})=>{
  8  |     test.setTimeout(60000)
  9  |      const context = await browser.newContext({
  10 |         storageState: ".auth/user.json"
  11 |     });
  12 |     const page = await context.newPage();
  13 | 
  14 |     const repo1 = new repoPage(page,name);
  15 |     const totpcode = new loginPage(page);
  16 |     await repo1.DeleteRepo();
  17 |     await repo1.ValidateDeleteConfirmDialog();
  18 |     // const code = await totpcode.getTOTPCode();
  19 | 
  20 |     // await totpcode.enterTOTPCodeAndSubmit(code);
  21 |     // await page.getByRole('button', { name: 'Verify' }).click();
> 22 |     await expect(page.getByText(`Your repository "${process.env.GITHUB_USERNAME}/${name}" was successfully deleted.`)).toBeVisible();
     |                                                                                                                        ^ Error: expect(locator).toBeVisible() failed
  23 | 
  24 | })
  25 | 
  26 | test('create a new repository',async({page})=>{
  27 |     test.setTimeout(60000)
  28 | 
  29 |     const visibility="Public"
  30 | 
  31 |     const repo1 = new repoPage(page,name);
  32 |     await repo1.navigate();
  33 |     await repo1.createRepoGeneral(name)
  34 |     await repo1.createRepoVisibilty('Public');  
  35 |     await repo1.createRepoReadme('on');
  36 |     await repo1.createGitIgnore('Node');
  37 |     await repo1.createLicense('MIT License');
  38 |     await repo1.chooseHashAlgorithm('SHA-256');
  39 |     await repo1.clickCreateRepoButton();
  40 |     await page.waitForTimeout(5000);
  41 |     await repo1.navigate();
  42 |     await repo1.validateCreatedRepo(name,visibility);
  43 | })
  44 | 
  45 | 
  46 | 
  47 | 
  48 | 
  49 | 
```