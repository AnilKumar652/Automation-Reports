# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: credentials/C22181791-verify-state-province-is-mandatory-for-global-credentials.spec.ts >> Credentials >> @regression C22181791: Verify State / Province is mandatory for Global Credentials when TRN-1853 is enabled
- Location: src/tests/credentials/C22181791-verify-state-province-is-mandatory-for-global-credentials.spec.ts:23:7

# Error details

```
Error: expect(received).toMatch(expected)

Expected pattern: /State\s*\/\s*Province is required/i
Received string:  ""
```

# Page snapshot

```yaml
- generic [ref=e1]:
  - link:
    - /url: "#main-content"
    - text: Skip to main content
  - banner [ref=e2]:
    - region [ref=e4]:
      - generic [ref=e5]:
        - generic [ref=e6]:
          - img [ref=e7]
          - heading [level=2] [ref=e8]: Super Admin
        - button [ref=e12] [cursor=pointer]
  - navigation [ref=e15]:
    - link [ref=e16] [cursor=pointer]:
      - /url: "#main-content"
      - text: Skip to main content
  - main [ref=e17]:
    - generic [ref=e20]:
      - generic [ref=e21]:
        - link [ref=e22] [cursor=pointer]:
          - /url: "#"
          - img [ref=e23]
        - generic [ref=e28]: Global Credentials
        - generic [ref=e30]:
          - button [ref=e31] [cursor=pointer]: Import Global Credentials
          - button [ref=e33] [cursor=pointer]: Add Global Credential
          - button [ref=e38] [cursor=pointer]
      - region [ref=e40]:
        - generic [ref=e43]:
          - search [ref=e46]:
            - generic [ref=e47]:
              - button [ref=e50] [cursor=pointer]:
                - generic [ref=e51]: Saved Views
              - button [ref=e56] [cursor=pointer]
            - generic [ref=e58]:
              - button [ref=e59] [cursor=pointer]: Filter
              - button [ref=e63] [cursor=pointer]: Columns
            - button [ref=e66] [cursor=pointer]
          - treegrid [ref=e71]:
            - rowgroup [ref=e72]:
              - row [ref=e73]:
                - columnheader [ref=e74]:
                  - checkbox [ref=e76] [cursor=pointer]
                  - generic [ref=e77]: Select
            - rowgroup [ref=e78]:
              - row [ref=e79]:
                - columnheader [ref=e80]:
                  - generic [ref=e82] [cursor=pointer]: ID
                - columnheader [ref=e83]:
                  - generic [ref=e85] [cursor=pointer]: Name
                - columnheader [ref=e86]:
                  - generic [ref=e88] [cursor=pointer]: Credential Type
                - columnheader [ref=e89]:
                  - generic [ref=e91] [cursor=pointer]: State / Province
                - columnheader [ref=e92]:
                  - generic [ref=e94] [cursor=pointer]: Issuing Authority
                - columnheader [ref=e95]:
                  - generic [ref=e97] [cursor=pointer]: Status
                - columnheader [ref=e98]:
                  - generic [ref=e100]: Credential Cycle
                - columnheader [ref=e101]:
                  - generic [ref=e103] [cursor=pointer]: Renewal Criteria
            - rowgroup [ref=e104]:
              - row [ref=e105]:
                - columnheader [ref=e106]:
                  - button [ref=e107] [cursor=pointer]
                  - generic [ref=e109]: Actions
            - rowgroup [ref=e110]:
              - row [ref=e111]:
                - gridcell [ref=e112]:
                  - checkbox [ref=e113] [cursor=pointer]
              - row [ref=e114]:
                - gridcell [ref=e115]:
                  - checkbox [ref=e116] [cursor=pointer]
              - row [ref=e117]:
                - gridcell [ref=e118]:
                  - checkbox [ref=e119] [cursor=pointer]
              - row [ref=e120]:
                - gridcell [ref=e121]:
                  - checkbox [ref=e122] [cursor=pointer]
              - row [ref=e123]:
                - gridcell [ref=e124]:
                  - checkbox [ref=e125] [cursor=pointer]
              - row [ref=e126]:
                - gridcell [ref=e127]:
                  - checkbox [ref=e128] [cursor=pointer]
              - row [ref=e129]:
                - gridcell [ref=e130]:
                  - checkbox [ref=e131] [cursor=pointer]
              - row [ref=e132]:
                - gridcell [ref=e133]:
                  - checkbox [ref=e134] [cursor=pointer]
              - row [ref=e135]:
                - gridcell [ref=e136]:
                  - checkbox [ref=e137] [cursor=pointer]
              - row [ref=e138]:
                - gridcell [ref=e139]:
                  - checkbox [ref=e140] [cursor=pointer]
            - rowgroup [ref=e141]:
              - row [ref=e142]:
                - gridcell [ref=e143]: FIR356
                - gridcell [ref=e144]: web services License
                - gridcell [ref=e145]: Fire (FIR)
                - gridcell [ref=e146]: National
                - gridcell [ref=e147]: Academic Fire Authority
                - gridcell [ref=e148]: Active
                - gridcell [ref=e149]: 1 Year(s)
                - gridcell [ref=e150]: Do not automatically renew / expire
              - row [ref=e151]:
                - gridcell [ref=e152]: AG7EMS033
                - gridcell [ref=e153]: AG7 Cred 033
                - gridcell [ref=e154]: EMS (EMS)
                - gridcell [ref=e155]: Virginia
                - gridcell [ref=e156]: "-"
                - gridcell [ref=e157]: Active
                - gridcell [ref=e158]: 2 Year(s)
                - gridcell [ref=e159]: Date all completion requirements met
              - row [ref=e160]:
                - gridcell [ref=e161]: AG7EMS001
                - gridcell [ref=e162]: AG7 Cred 001
                - gridcell [ref=e163]: EMS (EMS)
                - gridcell [ref=e164]: Virginia
                - gridcell [ref=e165]: "-"
                - gridcell [ref=e166]: Active
                - gridcell [ref=e167]: 2 Year(s)
                - gridcell [ref=e168]: Date all completion requirements met
              - row [ref=e169]:
                - gridcell [ref=e170]: AG7EMS002
                - gridcell [ref=e171]: AG7 Cred 002
                - gridcell [ref=e172]: EMS (EMS)
                - gridcell [ref=e173]: Virginia
                - gridcell [ref=e174]: "-"
                - gridcell [ref=e175]: Active
                - gridcell [ref=e176]: 2 Year(s)
                - gridcell [ref=e177]: Date all completion requirements met
              - row [ref=e178]:
                - gridcell [ref=e179]: AG7EMS003
                - gridcell [ref=e180]: AG7 Cred 003
                - gridcell [ref=e181]: EMS (EMS)
                - gridcell [ref=e182]: Virginia
                - gridcell [ref=e183]: "-"
                - gridcell [ref=e184]: Active
                - gridcell [ref=e185]: 2 Year(s)
                - gridcell [ref=e186]: Date all completion requirements met
              - row [ref=e187]:
                - gridcell [ref=e188]: AG7EMS004
                - gridcell [ref=e189]: AG7 Cred 004
                - gridcell [ref=e190]: EMS (EMS)
                - gridcell [ref=e191]: Virginia
                - gridcell [ref=e192]: "-"
                - gridcell [ref=e193]: Active
                - gridcell [ref=e194]: 2 Year(s)
                - gridcell [ref=e195]: Date all completion requirements met
              - row [ref=e196]:
                - gridcell [ref=e197]: AG7EMS005
                - gridcell [ref=e198]: AG7 Cred 005
                - gridcell [ref=e199]: EMS (EMS)
                - gridcell [ref=e200]: Virginia
                - gridcell [ref=e201]: "-"
                - gridcell [ref=e202]: Active
                - gridcell [ref=e203]: 2 Year(s)
                - gridcell [ref=e204]: Date all completion requirements met
              - row [ref=e205]:
                - gridcell [ref=e206]: AG7EMS006
                - gridcell [ref=e207]: AG7 Cred 006
                - gridcell [ref=e208]: EMS (EMS)
                - gridcell [ref=e209]: Virginia
                - gridcell [ref=e210]: "-"
                - gridcell [ref=e211]: Active
                - gridcell [ref=e212]: 2 Year(s)
                - gridcell [ref=e213]: Date all completion requirements met
              - row [ref=e214]:
                - gridcell [ref=e215]: AG7EMS007
                - gridcell [ref=e216]: AG7 Cred 007
                - gridcell [ref=e217]: EMS (EMS)
                - gridcell [ref=e218]: Virginia
                - gridcell [ref=e219]: "-"
                - gridcell [ref=e220]: Active
                - gridcell [ref=e221]: 2 Year(s)
                - gridcell [ref=e222]: Date all completion requirements met
              - row [ref=e223]:
                - gridcell [ref=e224]: AG7EMS008
                - gridcell [ref=e225]: AG7 Cred 008
                - gridcell [ref=e226]: EMS (EMS)
                - gridcell [ref=e227]: Virginia
                - gridcell [ref=e228]: "-"
                - gridcell [ref=e229]: Active
                - gridcell [ref=e230]: 2 Year(s)
                - gridcell [ref=e231]: Date all completion requirements met
            - rowgroup [ref=e232]:
              - row [ref=e233]:
                - gridcell [ref=e234]:
                  - generic [ref=e235]:
                    - button [ref=e236] [cursor=pointer]
                    - button [ref=e238] [cursor=pointer]
                    - button [ref=e240] [cursor=pointer]
              - row [ref=e242]:
                - gridcell [ref=e243]:
                  - generic [ref=e244]:
                    - button [ref=e245] [cursor=pointer]
                    - button [ref=e247] [cursor=pointer]
                    - button [ref=e249] [cursor=pointer]
              - row [ref=e251]:
                - gridcell [ref=e252]:
                  - generic [ref=e253]:
                    - button [ref=e254] [cursor=pointer]
                    - button [ref=e256] [cursor=pointer]
                    - button [ref=e258] [cursor=pointer]
              - row [ref=e260]:
                - gridcell [ref=e261]:
                  - generic [ref=e262]:
                    - button [ref=e263] [cursor=pointer]
                    - button [ref=e265] [cursor=pointer]
                    - button [ref=e267] [cursor=pointer]
              - row [ref=e269]:
                - gridcell [ref=e270]:
                  - generic [ref=e271]:
                    - button [ref=e272] [cursor=pointer]
                    - button [ref=e274] [cursor=pointer]
                    - button [ref=e276] [cursor=pointer]
              - row [ref=e278]:
                - gridcell [ref=e279]:
                  - generic [ref=e280]:
                    - button [ref=e281] [cursor=pointer]
                    - button [ref=e283] [cursor=pointer]
                    - button [ref=e285] [cursor=pointer]
              - row [ref=e287]:
                - gridcell [ref=e288]:
                  - generic [ref=e289]:
                    - button [ref=e290] [cursor=pointer]
                    - button [ref=e292] [cursor=pointer]
                    - button [ref=e294] [cursor=pointer]
              - row [ref=e296]:
                - gridcell [ref=e297]:
                  - generic [ref=e298]:
                    - button [ref=e299] [cursor=pointer]
                    - button [ref=e301] [cursor=pointer]
                    - button [ref=e303] [cursor=pointer]
              - row [ref=e305]:
                - gridcell [ref=e306]:
                  - generic [ref=e307]:
                    - button [ref=e308] [cursor=pointer]
                    - button [ref=e310] [cursor=pointer]
                    - button [ref=e312] [cursor=pointer]
              - row [ref=e314]:
                - gridcell [ref=e315]:
                  - generic [ref=e316]:
                    - button [ref=e317] [cursor=pointer]
                    - button [ref=e319] [cursor=pointer]
                    - button [ref=e321] [cursor=pointer]
            - rowgroup
          - generic [ref=e332]:
            - generic [ref=e333]: Showing 1 to 20 of 710 records
            - generic [ref=e334]: Page 1 of 36
            - button [ref=e337] [cursor=pointer]: "Page size: 20"
            - button [ref=e339] [cursor=pointer]
            - generic [ref=e341]:
              - button [disabled] [ref=e342]: Previous
              - button [ref=e344] [cursor=pointer]: Next
  - contentinfo [ref=e346]: © 2026 First Due
  - button [ref=e347] [cursor=pointer]
  - dialog "New Credential" [ref=e349]:
    - generic [ref=e351]:
      - generic [ref=e353]:
        - heading "New Credential" [level=2] [ref=e357]
        - button "Close" [ref=e358] [cursor=pointer]
      - generic [ref=e361]:
        - generic [ref=e364]:
          - generic [ref=e365]:
            - generic "Credential Name" [ref=e366]
            - generic [ref=e367]: "*"
          - textbox "Credential Name" [ref=e371]: paradigms Certificate
          - generic [ref=e375]: "Character limit: 21/100"
        - generic [ref=e378]:
          - generic [ref=e379]:
            - generic "Credential Type" [ref=e380]
            - generic [ref=e381]: "*"
          - generic "Open dropdown" [ref=e383]:
            - button "Fire (FIR)" [ref=e387]:
              - generic [ref=e388]: Fire (FIR)
        - generic [ref=e392]:
          - generic [ref=e393]:
            - generic "Credential ID" [ref=e394]
            - generic [ref=e395]: "*"
            - link "Manual entry" [ref=e397] [cursor=pointer]:
              - /url: "#"
          - textbox "Credential ID" [disabled] [ref=e401]: FIR389
        - generic [ref=e404]:
          - generic "State / Province" [ref=e406]
          - generic "Open dropdown" [ref=e408]:
            - button "Select state / province" [ref=e412]:
              - generic [ref=e413]: Select state / province
        - generic [ref=e417]:
          - generic "Issue Authority" [ref=e419]
          - generic "Open dropdown" [ref=e421]:
            - button "Select issue authority" [ref=e425]:
              - generic [ref=e426]: Select issue authority
        - generic [ref=e432]:
          - generic [ref=e433]: Allow user submissions
          - checkbox "Allow user submissions" [ref=e436]
        - generic [ref=e439]:
          - generic [ref=e440]: Description
          - generic [ref=e442]:
            - generic [ref=e443]:
              - generic [ref=e444]:
                - button "Bold" [ref=e445] [cursor=pointer]
                - button "Italic" [ref=e447] [cursor=pointer]
                - button "Heading 2" [ref=e449] [cursor=pointer]
                - button "Heading 3" [ref=e451] [cursor=pointer]
              - generic [ref=e453]:
                - button "Quote" [ref=e454] [cursor=pointer]
                - button "Unordered List" [ref=e456] [cursor=pointer]
                - button "Ordered List" [ref=e458] [cursor=pointer]
              - button "Link" [ref=e461] [cursor=pointer]
              - generic [ref=e463]:
                - button "Preview" [ref=e464] [cursor=pointer]
                - button "Side by Side" [ref=e466] [cursor=pointer]
                - button "Fullscreen" [ref=e468] [cursor=pointer]
            - application [ref=e470]:
              - text:    2  3       
              - generic [ref=e471]:
                - textbox "Description" [ref=e472]
                - generic [ref=e475]:
                  - generic: Description
        - generic [ref=e479]:
          - generic "Credential Cycle" [ref=e481]
          - spinbutton "Credential Cycle" [ref=e485]
          - generic [ref=e489]: Optional. Leave blank if the credential does not expire.
        - generic [ref=e492]:
          - generic "Cycle period" [ref=e494]
          - generic "Open dropdown" [ref=e496]:
            - button "Select period" [ref=e500]:
              - generic [ref=e501]: Select period
        - generic [ref=e505]:
          - generic "Linked Training Plan" [ref=e507]
          - generic "Open dropdown" [ref=e509]:
            - button "Show tooltip" [disabled] [ref=e514]:
              - generic "Open" [ref=e515] [cursor=pointer]
          - generic [ref=e523]: Select renewal criteria first.
        - generic [ref=e527]:
          - generic [ref=e529]:
            - heading "Prerequisite needed" [level=2] [ref=e531]
            - generic [ref=e532]: Enable if this credential requires other credentials to be completed first
          - checkbox "Toggle" [ref=e536]
        - generic [ref=e543]:
          - generic [ref=e545]:
            - heading "Grace Period" [level=2] [ref=e547]
            - generic [ref=e548]: Grace period for this credential
          - checkbox "Toggle" [ref=e552]
        - generic [ref=e557]:
          - generic [ref=e561]:
            - heading "Renewal Criteria" [level=2] [ref=e563]
            - generic [ref=e564]: Select a renewal criteria
          - generic [ref=e567]:
            - generic [ref=e569]:
              - generic [ref=e571] [cursor=pointer]:
                - option "Date all completion requirements met Automatically will renew the credential when the user reaches 100% prior to the expiration date" [ref=e572]
                - generic:
                  - generic:
                    - generic:
                      - generic "Date all completion requirements met"
                      - generic "Automatically will renew the credential when the user reaches 100% prior to the expiration date"
              - generic [ref=e574] [cursor=pointer]:
                - option "Date of expiration Automatically will renew the credential on the expiration date, regardless of completion progress" [ref=e575]
                - generic:
                  - generic:
                    - generic:
                      - generic "Date of expiration"
                      - generic "Automatically will renew the credential on the expiration date, regardless of completion progress"
              - generic [ref=e577] [cursor=pointer]:
                - option "Date of expiration with completion Automatically will renew the credential at date of expiration when user reaches 100%" [ref=e578]
                - generic:
                  - generic:
                    - generic:
                      - generic "Date of expiration with completion"
                      - generic "Automatically will renew the credential at date of expiration when user reaches 100%"
              - generic [ref=e580] [cursor=pointer]:
                - option "Do not automatically renew / expire For lifetime credentials or credentials tracked outside First Due. First Due will not automatically renew or expire them." [ref=e581]
                - generic:
                  - generic:
                    - generic:
                      - generic "Do not automatically renew / expire"
                      - generic "For lifetime credentials or credentials tracked outside First Due. First Due will not automatically renew or expire them."
            - generic [ref=e585]: Renewal criteria is required.
      - generic [ref=e587]:
        - button "Cancel" [ref=e588] [cursor=pointer]
        - button "Save" [active] [ref=e589] [cursor=pointer]: Save
  - alert [ref=e591]:
    - generic [ref=e596]:
      - generic [ref=e597]: Validation
      - generic [ref=e598]: Renewal criteria is required.
    - text: "!"
```

# Test source

```ts
  1  | import { test, expect } from '@/fixtures';
  2  | import { testrailCase } from '@/integrations/testrail';
  3  | import { CredentialsData } from '@/modules/credentials/data';
  4  | import {
  5  |   CloseGlobalCredentialModalTask,
  6  |   CreateGlobalCredentialTask,
  7  |   DismissCredentialValidationDialogTask,
  8  |   OpenAddGlobalCredentialModalTask,
  9  |   OpenGlobalCredentialsPageTask,
  10 |   SearchGlobalCredentialsTask,
  11 |   SubmitGlobalCredentialWithoutStateTask,
  12 | } from '@/modules/credentials/tasks';
  13 | import {
  14 |   CredentialValidationDialogTextQuestion,
  15 |   GlobalCredentialRowVisibleQuestion,
  16 |   IsAddGlobalCredentialModalOpenQuestion,
  17 |   IsGlobalCredentialsPageReadyQuestion,
  18 | } from '@/modules/credentials/questions';
  19 | 
  20 | test.describe('Credentials', () => {
  21 |   test.setTimeout(240_000);
  22 | 
  23 |   test('@regression C22181791: Verify State / Province is mandatory for Global Credentials when TRN-1853 is enabled', async ({
  24 |     superAdmin,
  25 |   }) => {
  26 |     test.info().annotations.push(testrailCase(22181791));
  27 | 
  28 |     const partial = {
  29 |       name: CredentialsData.uniqueGlobalCredentialName(),
  30 |       credentialId: CredentialsData.uniqueCredentialId(),
  31 |       type: 'Fire (FIR)',
  32 |     };
  33 | 
  34 |     await superAdmin.attemptsTo(OpenGlobalCredentialsPageTask.page());
  35 |     expect(await superAdmin.asks(IsGlobalCredentialsPageReadyQuestion.check())).toBe(true);
  36 | 
  37 |     await superAdmin.attemptsTo(OpenAddGlobalCredentialModalTask.form());
  38 | 
  39 |     await superAdmin.attemptsTo(SubmitGlobalCredentialWithoutStateTask.withPartialDataInOpenModal(partial));
  40 |     const validation = await superAdmin.asks(CredentialValidationDialogTextQuestion.displayed());
> 41 |     expect(validation).toMatch(/State\s*\/\s*Province is required/i);
     |                        ^ Error: expect(received).toMatch(expected)
  42 | 
  43 |     await superAdmin.attemptsTo(DismissCredentialValidationDialogTask.dialog());
  44 |     await superAdmin.attemptsTo(CloseGlobalCredentialModalTask.form());
  45 | 
  46 |     const credential = CredentialsData.validGlobalCredential();
  47 |     await superAdmin.attemptsTo(CreateGlobalCredentialTask.withData(credential));
  48 |     expect(await superAdmin.asks(IsAddGlobalCredentialModalOpenQuestion.check())).toBe(false);
  49 | 
  50 |     await superAdmin.attemptsTo(SearchGlobalCredentialsTask.forName(credential.name));
  51 |     expect(await superAdmin.asks(GlobalCredentialRowVisibleQuestion.named(credential.name))).toBe(true);
  52 |   });
  53 | });
  54 | 
```