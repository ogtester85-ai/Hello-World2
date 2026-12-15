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

Locator: locator('li').filter({ hasText: 'repo-626' }).first()
Expected: visible
Timeout: 5000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" locator('li').filter({ hasText: 'repo-626' }).first() with timeout 5000ms
  - waiting for locator('li').filter({ hasText: 'repo-626' }).first()

```

```yaml
- link "Skip to content":
  - /url: "#start-of-content"
- banner "Global navigation menu":
  - button "Open menu"
  - link "Homepage (g then d)":
    - /url: /
  - navigation "Breadcrumbs":
    - list:
      - listitem:
        - link "ogtester85-ai":
          - /url: /ogtester85-ai
  - button "Open quick search dialog, type / to search": Type / to search
  - button "Command palette (control k)"
  - link "Chat with Copilot":
    - /url: /copilot
  - button "Open Copilot…"
  - button "Create new..."
  - link "All issues (g then i)":
    - /url: /issues
  - link "All pull requests (g then p)":
    - /url: /pulls
  - link "All repositories":
    - /url: /repos
  - link "You have no unread notifications (g then n)":
    - /url: /notifications
  - button "Open user navigation menu":
    - img "User avatar"
  - heading "User navigation" [level=2]
  - navigation "User":
    - list:
      - listitem:
        - link "Overview":
          - /url: /ogtester85-ai
      - listitem:
        - link "Repositories (28)":
          - /url: /ogtester85-ai?tab=repositories
      - listitem:
        - link "Projects":
          - /url: /ogtester85-ai?tab=projects
      - listitem:
        - link "Packages":
          - /url: /ogtester85-ai?tab=packages
      - listitem:
        - link "Stars":
          - /url: /ogtester85-ai?tab=stars
- main:
  - link "Change your avatar":
    - /url: https://github.com/account
  - button "Set status"
  - heading "ogtester85-ai" [level=1]
  - button "Edit profile"
  - list
  - search "Repositories":
    - searchbox "Find a repository…": repo-626
    - group:
      - button "Type"
    - group:
      - button "Language"
    - group:
      - button "Sort"
  - link "New":
    - /url: /new
  - strong: "0"
  - text: results for repositories matching
  - strong: repo-626
  - text: sorted by
  - strong: last updated
  - link "Clear filter":
    - /url: /ogtester85-ai?tab=repositories
  - heading "ogtester85-ai doesn’t have any repositories that match." [level=2]
- contentinfo:
  - heading "Footer" [level=2]
  - link "GitHub Homepage":
    - /url: https://github.com
  - text: © 2026 GitHub, Inc.
  - navigation "Footer":
    - heading "Footer navigation" [level=3]
    - list "Footer navigation":
      - listitem:
        - link "Terms":
          - /url: https://docs.github.com/site-policy/github-terms/github-terms-of-service
      - listitem:
        - link "Privacy":
          - /url: https://docs.github.com/site-policy/privacy-policies/github-privacy-statement
      - listitem:
        - link "Security":
          - /url: https://github.com/security
      - listitem:
        - link "Status":
          - /url: https://www.githubstatus.com/
      - listitem:
        - link "Community":
          - /url: https://github.community/
      - listitem:
        - link "Docs":
          - /url: https://docs.github.com/
      - listitem:
        - link "Contact":
          - /url: https://support.github.com?tags=dotcom-footer
      - listitem:
        - button "Manage cookies"
      - listitem:
        - button "Do not share my personal information"
```

```
Error: expect(locator).toBeVisible() failed

Locator: locator('li').filter({ hasText: 'repo-626' }).first()
Expected: visible
Timeout: 5000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" locator('li').filter({ hasText: 'repo-626' }).first() with timeout 5000ms
  - waiting for locator('li').filter({ hasText: 'repo-626' }).first()

```

```yaml
- link "Skip to content":
  - /url: "#start-of-content"
- banner "Global navigation menu":
  - button "Open menu"
  - link "Homepage (g then d)":
    - /url: /
  - navigation "Breadcrumbs":
    - list:
      - listitem:
        - link "ogtester85-ai":
          - /url: /ogtester85-ai
  - button "Open quick search dialog, type / to search": Type / to search
  - button "Command palette (control k)"
  - link "Chat with Copilot":
    - /url: /copilot
  - button "Open Copilot…"
  - button "Create new..."
  - link "All issues (g then i)":
    - /url: /issues
  - link "All pull requests (g then p)":
    - /url: /pulls
  - link "All repositories":
    - /url: /repos
  - link "You have no unread notifications (g then n)":
    - /url: /notifications
  - button "Open user navigation menu":
    - img "User avatar"
  - heading "User navigation" [level=2]
  - navigation "User":
    - list:
      - listitem:
        - link "Overview":
          - /url: /ogtester85-ai
      - listitem:
        - link "Repositories (28)":
          - /url: /ogtester85-ai?tab=repositories
      - listitem:
        - link "Projects":
          - /url: /ogtester85-ai?tab=projects
      - listitem:
        - link "Packages":
          - /url: /ogtester85-ai?tab=packages
      - listitem:
        - link "Stars":
          - /url: /ogtester85-ai?tab=stars
- main:
  - link "Change your avatar":
    - /url: https://github.com/account
  - button "Set status"
  - heading "ogtester85-ai" [level=1]
  - button "Edit profile"
  - list
  - search "Repositories":
    - searchbox "Find a repository…": repo-626
    - group:
      - button "Type"
    - group:
      - button "Language"
    - group:
      - button "Sort"
  - link "New":
    - /url: /new
  - strong: "0"
  - text: results for repositories matching
  - strong: repo-626
  - text: sorted by
  - strong: last updated
  - link "Clear filter":
    - /url: /ogtester85-ai?tab=repositories
  - heading "ogtester85-ai doesn’t have any repositories that match." [level=2]
- contentinfo:
  - heading "Footer" [level=2]
  - link "GitHub Homepage":
    - /url: https://github.com
  - text: © 2026 GitHub, Inc.
  - navigation "Footer":
    - heading "Footer navigation" [level=3]
    - list "Footer navigation":
      - listitem:
        - link "Terms":
          - /url: https://docs.github.com/site-policy/github-terms/github-terms-of-service
      - listitem:
        - link "Privacy":
          - /url: https://docs.github.com/site-policy/privacy-policies/github-privacy-statement
      - listitem:
        - link "Security":
          - /url: https://github.com/security
      - listitem:
        - link "Status":
          - /url: https://www.githubstatus.com/
      - listitem:
        - link "Community":
          - /url: https://github.community/
      - listitem:
        - link "Docs":
          - /url: https://docs.github.com/
      - listitem:
        - link "Contact":
          - /url: https://support.github.com?tags=dotcom-footer
      - listitem:
        - button "Manage cookies"
      - listitem:
        - button "Do not share my personal information"
```

# Test source

```ts
  1  | import {test,expect , type Page , type Locator} from '@playwright/test'
  2  | 
  3  | export class commonPOMs{
  4  |     readonly page:Page
  5  |     readonly visibilityOptionMenu:Locator
  6  | 
  7  | 
  8  |     constructor(page:Page){
  9  |         this.page=page;
  10 |         this.visibilityOptionMenu = page.locator('.prc-ActionMenu-ActionMenuContainer-Om1Qz')
  11 | 
  12 |     }
  13 |     
  14 | 
  15 |     async dropdownMenu1(dropdownName:string , optionName:string){
  16 |      await this.page.getByRole('button',{name:dropdownName}).click();
  17 |       await this.page.locator('li').filter({ hasText: optionName }).first().click();
  18 |      const repoVisibilty = this.page.getByText(optionName,{exact:true});
  19 | 
  20 |     }
  21 |     async dropdownMenuWithSearch(dropdownName:string , optionName:string, searchPlaceholder:string){
  22 |       await this.page.getByRole('button',{name:dropdownName}).click();
  23 |       const dropdownMenu = this.page.locator('.prc-SelectPanel-Wrapper-OD-e6')
  24 |       await dropdownMenu.getByPlaceholder(searchPlaceholder).fill(optionName);
  25 |       await this.page.locator('li').filter({ hasText: optionName }).first().click();
  26 |       
  27 |     }
  28 |     async searchFunction(searchingWord:string , placeholdeText:string){
  29 |     await this.page.getByPlaceholder(placeholdeText).fill(searchingWord);
> 30 |     await expect(this.page.locator('li').filter({ hasText: searchingWord }).first()).toBeVisible();
     |                                                                                      ^ Error: expect(locator).toBeVisible() failed
  31 |     }
  32 | 
  33 |     
  34 |     
  35 |     
  36 | }
```