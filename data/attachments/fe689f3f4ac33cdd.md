# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: credentials/C7135673-verify-clone-action-duplicates-a-credential-successfully.spec.ts >> Credentials >> @smoke @regression C7135673: Verify clone action duplicates a credential successfully
- Location: src/tests/credentials/C7135673-verify-clone-action-duplicates-a-credential-successfully.spec.ts:19:7

# Error details

```
TimeoutError: page.waitForFunction: Timeout 10000ms exceeded.
```

# Page snapshot

```yaml
- generic [ref=e1]:
  - link:
    - /url: "#main-content"
    - text: Skip to main content
  - navigation [ref=e2]:
    - link [ref=e3] [cursor=pointer]:
      - /url: "#main-content"
      - text: Skip to main content
  - main [ref=e4]:
    - generic [ref=e7]:
      - generic [ref=e8]:
        - link [ref=e9] [cursor=pointer]:
          - /url: "#"
          - img [ref=e10]
        - generic [ref=e15]: Credentials
        - generic [ref=e17]:
          - button [ref=e18] [cursor=pointer]: Import Global Credentials
          - button [ref=e20] [cursor=pointer]: Add Credential
          - button [ref=e25] [cursor=pointer]
      - region [ref=e27]:
        - generic [ref=e30]:
          - search [ref=e33]:
            - generic [ref=e34]:
              - button [ref=e37] [cursor=pointer]:
                - generic [ref=e38]: Saved Views
              - button [ref=e43] [cursor=pointer]
            - generic [ref=e45]:
              - button [ref=e46] [cursor=pointer]: Filter
              - button [ref=e50] [cursor=pointer]: Columns
            - button [ref=e53] [cursor=pointer]
          - treegrid [ref=e58]:
            - rowgroup [ref=e59]:
              - row [ref=e60]:
                - columnheader [ref=e61]:
                  - checkbox [ref=e63] [cursor=pointer]
                  - generic [ref=e64]: Select
            - rowgroup [ref=e65]:
              - row [ref=e66]:
                - columnheader [ref=e67]:
                  - generic [ref=e69] [cursor=pointer]: ID
                - columnheader [ref=e70]:
                  - generic [ref=e72] [cursor=pointer]: Name
                - columnheader [ref=e73]:
                  - generic [ref=e75]: Associated Topics
                - columnheader [ref=e76]:
                  - generic [ref=e78]: Associated Categories
                - columnheader [ref=e79]:
                  - generic [ref=e81]: Associated Courses
                - columnheader [ref=e82]:
                  - generic [ref=e84] [cursor=pointer]: State / Province
                - columnheader [ref=e85]:
                  - generic [ref=e87] [cursor=pointer]: Issuing Authority
                - columnheader [ref=e88]:
                  - generic [ref=e90] [cursor=pointer]: Completion Type
            - rowgroup [ref=e91]:
              - row [ref=e92]:
                - columnheader [ref=e93]:
                  - button [ref=e94] [cursor=pointer]
                  - generic [ref=e96]: Actions
            - rowgroup [ref=e97]:
              - row [ref=e98]:
                - gridcell [ref=e99]:
                  - checkbox [ref=e100] [cursor=pointer]
              - row [ref=e101]:
                - gridcell [ref=e102]:
                  - checkbox [ref=e103] [cursor=pointer]
              - row [ref=e104]:
                - gridcell [ref=e105]:
                  - checkbox [ref=e106] [cursor=pointer]
              - row [ref=e107]:
                - gridcell [ref=e108]:
                  - checkbox [ref=e109] [cursor=pointer]
              - row [ref=e110]:
                - gridcell [ref=e111]:
                  - checkbox [ref=e112] [cursor=pointer]
              - row [ref=e113]:
                - gridcell [ref=e114]:
                  - checkbox [ref=e115] [cursor=pointer]
              - row [ref=e116]:
                - gridcell [ref=e117]:
                  - checkbox [ref=e118] [cursor=pointer]
              - row [ref=e119]:
                - gridcell [ref=e120]:
                  - checkbox [ref=e121] [cursor=pointer]
              - row [ref=e122]:
                - gridcell [ref=e123]:
                  - checkbox [ref=e124] [cursor=pointer]
              - row [ref=e125]:
                - gridcell [ref=e126]:
                  - checkbox [ref=e127] [cursor=pointer]
              - row [ref=e128]:
                - gridcell [ref=e129]:
                  - checkbox [ref=e130] [cursor=pointer]
            - rowgroup [ref=e131]:
              - row [ref=e132]:
                - gridcell [ref=e133]: FIR10
                - gridcell [ref=e134]: AgCred-1789103286165
                - gridcell [ref=e135]
                - gridcell [ref=e136]
                - gridcell [ref=e137]
                - gridcell [ref=e138]: National
                - gridcell [ref=e139]: Academic Fire Authority
                - gridcell [ref=e140]: Course Requirement
              - row [ref=e141]:
                - gridcell [ref=e142]: FIR691677
                - gridcell [ref=e143]: partnerships Certificate
                - gridcell [ref=e144]
                - gridcell [ref=e145]
                - gridcell [ref=e146]
                - gridcell [ref=e147]: National
                - gridcell [ref=e148]: Academic Fire Authority
                - gridcell [ref=e149]
              - row [ref=e150]:
                - gridcell [ref=e151]: FIR691654
                - gridcell [ref=e152]: AutoGlobalCred-1789276907618
                - gridcell [ref=e153]
                - gridcell [ref=e154]
                - gridcell [ref=e155]
                - gridcell [ref=e156]: National
                - gridcell [ref=e157]: Academic Fire Authority
                - gridcell [ref=e158]
              - row [ref=e159]:
                - gridcell [ref=e160]: FIR4
                - gridcell [ref=e161]: AutoGlobalCred-1788844158616
                - gridcell [ref=e162]
                - gridcell [ref=e163]
                - gridcell [ref=e164]
                - gridcell [ref=e165]: National
                - gridcell [ref=e166]: Academic Fire Authority
                - gridcell [ref=e167]
              - row [ref=e168]:
                - gridcell [ref=e169]: FIR6
                - gridcell [ref=e170]: AutoGlobalCred-1788930474263
                - gridcell [ref=e171]
                - gridcell [ref=e172]
                - gridcell [ref=e173]
                - gridcell [ref=e174]: National
                - gridcell [ref=e175]: Academic Fire Authority
                - gridcell [ref=e176]
              - row [ref=e177]:
                - gridcell [ref=e178]: FIR8
                - gridcell [ref=e179]: AutoGlobalCred-1789017051643
                - gridcell [ref=e180]
                - gridcell [ref=e181]
                - gridcell [ref=e182]
                - gridcell [ref=e183]: National
                - gridcell [ref=e184]: Academic Fire Authority
                - gridcell [ref=e185]
              - row [ref=e186]:
                - gridcell [ref=e187]: FIR329264
                - gridcell [ref=e188]: AgCred-1789103329264
                - gridcell [ref=e189]
                - gridcell [ref=e190]
                - gridcell [ref=e191]
                - gridcell [ref=e192]: National
                - gridcell [ref=e193]: Academic Fire Authority
                - gridcell [ref=e194]: Course Requirement
              - row [ref=e195]:
                - gridcell [ref=e196]: FIR691656
                - gridcell [ref=e197]: AutoGlobalCred-1789363691900
                - gridcell [ref=e198]
                - gridcell [ref=e199]
                - gridcell [ref=e200]
                - gridcell [ref=e201]: National
                - gridcell [ref=e202]: Academic Fire Authority
                - gridcell [ref=e203]
              - row [ref=e204]:
                - gridcell [ref=e205]: FIR691660
                - gridcell [ref=e206]: AutoGlobalCred-1789535730135
                - gridcell [ref=e207]
                - gridcell [ref=e208]
                - gridcell [ref=e209]
                - gridcell [ref=e210]: National
                - gridcell [ref=e211]: Academic Fire Authority
                - gridcell [ref=e212]
              - row [ref=e213]:
                - gridcell [ref=e214]: FIR691664
                - gridcell [ref=e215]: ROI Certificate
                - gridcell [ref=e216]
                - gridcell [ref=e217]
                - gridcell [ref=e218]
                - gridcell [ref=e219]: National
                - gridcell [ref=e220]: Academic Fire Authority
                - gridcell [ref=e221]
              - row [ref=e222]:
                - gridcell [ref=e223]: FIR691667
                - gridcell [ref=e224]: ROI Credential
                - gridcell [ref=e225]
                - gridcell [ref=e226]
                - gridcell [ref=e227]
                - gridcell [ref=e228]: National
                - gridcell [ref=e229]: Academic Fire Authority
                - gridcell [ref=e230]
            - rowgroup [ref=e231]:
              - row [ref=e232]:
                - gridcell [ref=e233]:
                  - generic [ref=e234]:
                    - button [ref=e235] [cursor=pointer]
                    - button [ref=e237] [cursor=pointer]
                    - button [ref=e239] [cursor=pointer]
              - row [ref=e241]:
                - gridcell [ref=e242]:
                  - generic [ref=e243]:
                    - button [ref=e244] [cursor=pointer]
                    - button [ref=e246] [cursor=pointer]
                    - button [ref=e248] [cursor=pointer]
              - row [ref=e250]:
                - gridcell [ref=e251]:
                  - generic [ref=e252]:
                    - button [ref=e253] [cursor=pointer]
                    - button [ref=e255] [cursor=pointer]
                    - button [ref=e257] [cursor=pointer]
              - row [ref=e259]:
                - gridcell [ref=e260]:
                  - generic [ref=e261]:
                    - button [ref=e262] [cursor=pointer]
                    - button [ref=e264] [cursor=pointer]
                    - button [ref=e266] [cursor=pointer]
              - row [ref=e268]:
                - gridcell [ref=e269]:
                  - generic [ref=e270]:
                    - button [ref=e271] [cursor=pointer]
                    - button [ref=e273] [cursor=pointer]
                    - button [ref=e275] [cursor=pointer]
              - row [ref=e277]:
                - gridcell [ref=e278]:
                  - generic [ref=e279]:
                    - button [ref=e280] [cursor=pointer]
                    - button [ref=e282] [cursor=pointer]
                    - button [ref=e284] [cursor=pointer]
              - row [ref=e286]:
                - gridcell [ref=e287]:
                  - generic [ref=e288]:
                    - button [ref=e289] [cursor=pointer]
                    - button [ref=e291] [cursor=pointer]
                    - button [ref=e293] [cursor=pointer]
              - row [ref=e295]:
                - gridcell [ref=e296]:
                  - generic [ref=e297]:
                    - button [ref=e298] [cursor=pointer]
                    - button [ref=e300] [cursor=pointer]
                    - button [ref=e302] [cursor=pointer]
              - row [ref=e304]:
                - gridcell [ref=e305]:
                  - generic [ref=e306]:
                    - button [ref=e307] [cursor=pointer]
                    - button [ref=e309] [cursor=pointer]
                    - button [ref=e311] [cursor=pointer]
              - row [ref=e313]:
                - gridcell [ref=e314]:
                  - generic [ref=e315]:
                    - button [ref=e316] [cursor=pointer]
                    - button [ref=e318] [cursor=pointer]
                    - button [ref=e320] [cursor=pointer]
              - row [ref=e322]:
                - gridcell [ref=e323]:
                  - generic [ref=e324]:
                    - button [ref=e325] [cursor=pointer]
                    - button [ref=e327] [cursor=pointer]
                    - button [ref=e329] [cursor=pointer]
            - rowgroup
          - generic [ref=e335]:
            - generic [ref=e336]: Showing 1 to 20 of 82 records
            - generic [ref=e337]: Page 1 of 5
            - button [ref=e340] [cursor=pointer]: "Page size: 20"
            - button [ref=e342] [cursor=pointer]
            - generic [ref=e344]:
              - button [disabled] [ref=e345]: Previous
              - button [ref=e347] [cursor=pointer]: Next
  - contentinfo [ref=e349]: © 2026 First Due
  - dialog "New Credential" [ref=e351]:
    - generic [ref=e353]:
      - generic [ref=e355]:
        - heading "New Credential" [level=2] [ref=e359]
        - button "Close" [ref=e360] [cursor=pointer]
      - generic [ref=e363]:
        - generic [ref=e365]:
          - strong [ref=e370]: Total Credential Hours
          - generic [ref=e374]: 00:00
        - generic [ref=e377]:
          - generic [ref=e378]:
            - generic "Name" [ref=e379]
            - generic [ref=e380]: "*"
          - textbox "Name" [ref=e384]: solutions Certificate
          - generic [ref=e388]: "Character limit: 21/100"
        - generic [ref=e391]:
          - generic [ref=e392]:
            - generic "Credential Type" [ref=e393]
            - generic [ref=e394]: "*"
          - generic "Open dropdown" [ref=e396]:
            - button "Fire (FIR)" [ref=e400]:
              - generic [ref=e401]: Fire (FIR)
        - generic [ref=e405]:
          - generic [ref=e406]:
            - generic "Credential ID" [ref=e407]
            - generic [ref=e408]: "*"
            - link "Manual entry" [active] [ref=e410] [cursor=pointer]:
              - /url: "#"
          - textbox "Credential ID" [disabled] [ref=e414]: FIR691713
        - generic [ref=e417]:
          - generic "State/Province" [ref=e419]
          - generic "Open dropdown" [ref=e421]:
            - button "Select" [ref=e425]:
              - generic [ref=e426]: Select
        - generic [ref=e430]:
          - generic "Issue Authority" [ref=e432]
          - generic "Open dropdown" [ref=e434]:
            - button "Select" [ref=e438]:
              - generic [ref=e439]: Select
        - generic [ref=e443]:
          - generic "Credential Cycle (Optional)" [ref=e445]
          - spinbutton "Credential Cycle (Optional)" [ref=e449]
          - generic [ref=e453]: Leave blank if the credential does not expire.
        - generic [ref=e456]:
          - generic "Cycle period" [ref=e458]
          - generic "Open dropdown" [ref=e460]:
            - button "Select period" [ref=e464]:
              - generic [ref=e465]: Select period
        - generic [ref=e468]:
          - generic [ref=e472]:
            - heading "Renewal Criteria" [level=2] [ref=e474]
            - generic [ref=e475]: Select a renewal criteria
          - generic [ref=e480]:
            - generic [ref=e482] [cursor=pointer]:
              - option "Date all completion requirements met Automatically will renew the credential when the user reaches 100% prior to the expiration date" [ref=e483]
              - generic:
                - generic:
                  - generic:
                    - generic "Date all completion requirements met"
                    - generic "Automatically will renew the credential when the user reaches 100% prior to the expiration date"
            - generic [ref=e485] [cursor=pointer]:
              - option "Date of expiration Automatically will renew the credential on the expiration date, regardless of completion progress" [ref=e486]
              - generic:
                - generic:
                  - generic:
                    - generic "Date of expiration"
                    - generic "Automatically will renew the credential on the expiration date, regardless of completion progress"
            - generic [ref=e488] [cursor=pointer]:
              - option "Date of expiration with completion Automatically will renew the credential at date of expiration when user reaches 100%" [ref=e489]
              - generic:
                - generic:
                  - generic:
                    - generic "Date of expiration with completion"
                    - generic "Automatically will renew the credential at date of expiration when user reaches 100%"
            - generic [ref=e491] [cursor=pointer]:
              - option "Do not automatically renew / expire For lifetime credentials or credentials tracked outside First Due. First Due will not automatically renew or expire them." [ref=e492]
              - generic:
                - generic:
                  - generic:
                    - generic "Do not automatically renew / expire"
                    - generic "For lifetime credentials or credentials tracked outside First Due. First Due will not automatically renew or expire them."
        - generic [ref=e496]:
          - generic [ref=e498]:
            - heading "Prerequisite needed" [level=2] [ref=e500]
            - generic [ref=e501]: Enable if this credential requires other credentials to be completed first
          - checkbox "Toggle" [ref=e505]
        - generic [ref=e512]:
          - generic [ref=e514]:
            - heading "Grace Period" [level=2] [ref=e516]
            - generic [ref=e517]: Grace period for this credential
          - checkbox "Toggle" [ref=e521]
        - generic [ref=e529]:
          - generic [ref=e530]: Allow User Submission
          - checkbox "Allow User Submission" [ref=e533]
        - generic [ref=e537]:
          - generic [ref=e538]:
            - generic "Credential Completion Type" [ref=e539]
            - generic [ref=e540]: "*"
          - generic "Open dropdown" [ref=e542]:
            - button "Course Requirement" [ref=e546]:
              - generic [ref=e547]: Course Requirement
        - generic "A Completion Type is selected but no criteria are attached. This credential is treated as unconfigured for tracking and forecasting." [ref=e553]
        - generic [ref=e554]:
          - button "Add Category" [ref=e557] [cursor=pointer]: Add Category
          - button "Add Topic" [ref=e561] [cursor=pointer]: Add Topic
          - button "Add Course" [ref=e565] [cursor=pointer]: Add Course
      - generic [ref=e568]:
        - button "Cancel" [ref=e569] [cursor=pointer]
        - button "Save" [ref=e570] [cursor=pointer]: Save
  - button "Chat" [ref=e572] [cursor=pointer]
```

# Test source

```ts
  1  | import type { Actor } from '@/framework';
  2  | import { Task } from '@/framework';
  3  | import { BrowseTheWeb } from '@/framework/abilities/BrowseTheWeb';
  4  | 
  5  | export class ToggleCredentialAutogenerateTask extends Task {
  6  |   private constructor(private readonly enabled: boolean) {
  7  |     super();
  8  |   }
  9  | 
  10 |   static on(): ToggleCredentialAutogenerateTask {
  11 |     return new ToggleCredentialAutogenerateTask(true);
  12 |   }
  13 | 
  14 |   static off(): ToggleCredentialAutogenerateTask {
  15 |     return new ToggleCredentialAutogenerateTask(false);
  16 |   }
  17 | 
  18 |   async performAs(actor: Actor): Promise<void> {
  19 |     const { page } = actor.abilityTo(BrowseTheWeb);
  20 |     const manualEntryLink = page.getByRole('link', { name: 'Manual entry' });
  21 |     const autogenerateLink = page.getByRole('link', { name: 'Autogenerate' });
  22 |     const idInput = page.locator('[data-testid="input_certification_id"]');
  23 | 
  24 |     if (this.enabled) {
  25 |       if (await manualEntryLink.isVisible()) {
  26 |         await manualEntryLink.click({ force: true });
  27 |         await autogenerateLink.waitFor({ state: 'visible', timeout: 10_000 });
  28 |         await autogenerateLink.click({ force: true });
  29 |       } else if (await autogenerateLink.isVisible()) {
  30 |         await autogenerateLink.click({ force: true });
  31 |       } else {
  32 |         const toggle = page.locator('[data-testid="auto-generate-xref-id"] .s-switch').first()
  33 |           .or(page.locator('[data-testid="auto-generate-xref-id"]'));
  34 |         if (await toggle.count()) {
  35 |           await toggle.click({ force: true });
  36 |         }
  37 |       }
  38 | 
  39 |       await page.waitForFunction(() => {
  40 |         const input = document.querySelector('[data-testid="input_certification_id"]') as HTMLInputElement | null;
  41 |         return Boolean(input?.disabled && input.value?.trim());
  42 |       }, { timeout: 15_000 });
  43 | 
  44 |       const currentId = (await idInput.inputValue()).trim();
  45 |       if (!currentId || /^FIR\d{1,4}$/i.test(currentId)) {
  46 |         if (await manualEntryLink.isVisible()) {
  47 |           await manualEntryLink.click({ force: true });
  48 |           await autogenerateLink.waitFor({ state: 'visible', timeout: 10_000 });
  49 |           await autogenerateLink.click({ force: true });
  50 |           await page.waitForFunction(() => {
  51 |             const input = document.querySelector('[data-testid="input_certification_id"]') as HTMLInputElement | null;
  52 |             return Boolean(input?.disabled && input.value?.trim() && !/^FIR\d{1,4}$/i.test(input.value.trim()));
  53 |           }, { timeout: 15_000 }).catch(() => undefined);
  54 |         }
  55 |       }
  56 |       return;
  57 |     }
  58 | 
  59 |     if (await manualEntryLink.isVisible()) {
  60 |       await manualEntryLink.click({ force: true });
  61 |     }
  62 | 
  63 |     await idInput.waitFor({ state: 'visible', timeout: 10_000 });
> 64 |     await page.waitForFunction(() => {
     |                ^ TimeoutError: page.waitForFunction: Timeout 10000ms exceeded.
  65 |       const input = document.querySelector('[data-testid="input_certification_id"]') as HTMLInputElement | null;
  66 |       return Boolean(input && !input.disabled);
  67 |     }, { timeout: 10_000 });
  68 |   }
  69 | }
  70 | 
```