# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: credentials/C58114-verify-third-edit-of-credential-in-personnel-updates-correctly.spec.ts >> Credentials — Personnel >> @smoke @regression C58114: Verify third edit of credential in Personnel updates correctly
- Location: src/tests/credentials/C58114-verify-third-edit-of-credential-in-personnel-updates-correctly.spec.ts:20:7

# Error details

```
TimeoutError: locator.waitFor: Timeout 30000ms exceeded.
Call log:
  - waiting for getByRole('row', { name: /halFD@firstduesizeup.com/i }).first() to be visible

```

# Page snapshot

```yaml
- generic [ref=e1]:
  - link "Skip to main content":
    - /url: "#main-content"
  - banner
  - navigation "Primary navigation" [ref=e2]:
    - link "Skip to main content" [ref=e3] [cursor=pointer]:
      - /url: "#main-content"
  - main "Main content area" [ref=e4]:
    - generic [ref=e7]:
      - generic [ref=e8]:
        - link "Show main sidebar" [ref=e9] [cursor=pointer]:
          - /url: "#"
          - img [ref=e10]
        - generic [ref=e16]: User List
        - generic [ref=e18]:
          - generic [ref=e19]:
            - button "Bulk" [disabled] [ref=e22]: Bulk
            - button "Add" [ref=e24] [cursor=pointer]: Add
          - button "Help" [ref=e29] [cursor=pointer]
      - generic [ref=e34]:
        - search [ref=e37]:
          - generic [ref=e38]:
            - generic "More options" [ref=e40]:
              - button "Saved Views" [ref=e41] [cursor=pointer]:
                - generic [ref=e42]: Saved Views
            - generic "More options" [ref=e46]:
              - button "Open actions menu" [ref=e47] [cursor=pointer]
          - button "Open Filters" [ref=e50] [cursor=pointer]: Filter
          - generic [ref=e54]:
            - button "Trigger search" [ref=e55] [cursor=pointer]
            - searchbox "Search..." [active] [ref=e57]
        - treegrid [ref=e61]:
          - rowgroup [ref=e62]:
            - row "Select" [ref=e63]:
              - columnheader "Select" [ref=e64]:
                - checkbox [ref=e66] [cursor=pointer]
                - generic [ref=e67]: Select
          - rowgroup [ref=e68]:
            - row "Id Email Public Name Limit Dispatches Send SMS? Push Notifications Active Area(s)" [ref=e69]:
              - columnheader "Id" [ref=e70]:
                - generic [ref=e72] [cursor=pointer]: Id
              - columnheader "Email" [ref=e73]:
                - generic [ref=e75] [cursor=pointer]: Email
              - columnheader "Public Name" [ref=e76]:
                - generic [ref=e78] [cursor=pointer]: Public Name
              - columnheader "Limit Dispatches" [ref=e79]:
                - generic [ref=e81] [cursor=pointer]: Limit Dispatches
              - columnheader "Send SMS?" [ref=e82]:
                - generic [ref=e84] [cursor=pointer]: Send SMS?
              - columnheader "Push Notifications" [ref=e85]:
                - generic [ref=e87] [cursor=pointer]: Push Notifications
              - columnheader "Active" [ref=e88]:
                - generic [ref=e90] [cursor=pointer]: Active
              - columnheader "Area(s)" [ref=e91]:
                - generic [ref=e93]: Area(s)
          - rowgroup [ref=e94]:
            - row "Actions" [ref=e95]:
              - columnheader "Actions" [ref=e96]:
                - generic [ref=e97]: Actions
          - rowgroup [ref=e98]:
            - row "Press Space to toggle row selection (unchecked)" [ref=e99]:
              - gridcell "Press Space to toggle row selection (unchecked)" [ref=e100]:
                - checkbox "Press Space to toggle row selection (unchecked)" [ref=e101] [cursor=pointer]
            - row "Press Space to toggle row selection (unchecked)" [ref=e102]:
              - gridcell "Press Space to toggle row selection (unchecked)" [ref=e103]:
                - checkbox "Press Space to toggle row selection (unchecked)" [ref=e104] [cursor=pointer]
            - row "Press Space to toggle row selection (unchecked)" [ref=e105]:
              - gridcell "Press Space to toggle row selection (unchecked)" [ref=e106]:
                - checkbox "Press Space to toggle row selection (unchecked)" [ref=e107] [cursor=pointer]
            - row "Press Space to toggle row selection (unchecked)" [ref=e108]:
              - gridcell "Press Space to toggle row selection (unchecked)" [ref=e109]:
                - checkbox "Press Space to toggle row selection (unchecked)" [ref=e110] [cursor=pointer]
            - row "Press Space to toggle row selection (unchecked)" [ref=e111]:
              - gridcell "Press Space to toggle row selection (unchecked)" [ref=e112]:
                - checkbox "Press Space to toggle row selection (unchecked)" [ref=e113] [cursor=pointer]
            - row "Press Space to toggle row selection (unchecked)" [ref=e114]:
              - gridcell "Press Space to toggle row selection (unchecked)" [ref=e115]:
                - checkbox "Press Space to toggle row selection (unchecked)" [ref=e116] [cursor=pointer]
            - row "Press Space to toggle row selection (unchecked)" [ref=e117]:
              - gridcell "Press Space to toggle row selection (unchecked)" [ref=e118]:
                - checkbox "Press Space to toggle row selection (unchecked)" [ref=e119] [cursor=pointer]
            - row "Press Space to toggle row selection (unchecked)" [ref=e120]:
              - gridcell "Press Space to toggle row selection (unchecked)" [ref=e121]:
                - checkbox "Press Space to toggle row selection (unchecked)" [ref=e122] [cursor=pointer]
            - row "Press Space to toggle row selection (unchecked)" [ref=e123]:
              - gridcell "Press Space to toggle row selection (unchecked)" [ref=e124]:
                - checkbox "Press Space to toggle row selection (unchecked)" [ref=e125] [cursor=pointer]
            - row "Press Space to toggle row selection (unchecked)" [ref=e126]:
              - gridcell "Press Space to toggle row selection (unchecked)" [ref=e127]:
                - checkbox "Press Space to toggle row selection (unchecked)" [ref=e128] [cursor=pointer]
            - row "Press Space to toggle row selection (unchecked)" [ref=e129]:
              - gridcell "Press Space to toggle row selection (unchecked)" [ref=e130]:
                - checkbox "Press Space to toggle row selection (unchecked)" [ref=e131] [cursor=pointer]
          - rowgroup "Grid columns" [ref=e132]:
            - row "229572 Sean.Orn55@gmail.com Jo Olson Mark" [ref=e133]:
              - gridcell "229572" [ref=e134]
              - gridcell "Sean.Orn55@gmail.com" [ref=e135]:
                - generic [ref=e138]: Sean.Orn55@gmail.com
              - gridcell "Jo Olson" [ref=e139]:
                - generic [ref=e142]: Jo Olson
              - gridcell [ref=e143]
              - gridcell [ref=e147]
              - gridcell [ref=e151]
              - gridcell [ref=e155]
              - gridcell "Mark" [ref=e159]:
                - generic [ref=e162]: Mark
            - row "232716 Krystina_Smitham14@gmail.com Shaina Runolfsdottir Mark" [ref=e163]:
              - gridcell "232716" [ref=e164]
              - gridcell "Krystina_Smitham14@gmail.com" [ref=e165]:
                - generic [ref=e168]: Krystina_Smitham14@gmail.com
              - gridcell "Shaina Runolfsdottir" [ref=e169]:
                - generic [ref=e172]: Shaina Runolfsdottir
              - gridcell [ref=e173]
              - gridcell [ref=e177]
              - gridcell [ref=e181]
              - gridcell [ref=e185]
              - gridcell "Mark" [ref=e189]:
                - generic [ref=e192]: Mark
            - row "232717 Gary.Homenick@gmail.com Gerardo Rohan Mark" [ref=e193]:
              - gridcell "232717" [ref=e194]
              - gridcell "Gary.Homenick@gmail.com" [ref=e195]:
                - generic [ref=e198]: Gary.Homenick@gmail.com
              - gridcell "Gerardo Rohan" [ref=e199]:
                - generic [ref=e202]: Gerardo Rohan
              - gridcell [ref=e203]
              - gridcell [ref=e207]
              - gridcell [ref=e211]
              - gridcell [ref=e215]
              - gridcell "Mark" [ref=e219]:
                - generic [ref=e222]: Mark
            - row "229763 Thad_Gleichner@gmail.com Rolando Greenholt Mark" [ref=e223]:
              - gridcell "229763" [ref=e224]
              - gridcell "Thad_Gleichner@gmail.com" [ref=e225]:
                - generic [ref=e228]: Thad_Gleichner@gmail.com
              - gridcell "Rolando Greenholt" [ref=e229]:
                - generic [ref=e232]: Rolando Greenholt
              - gridcell [ref=e233]
              - gridcell [ref=e237]
              - gridcell [ref=e241]
              - gridcell [ref=e245]
              - gridcell "Mark" [ref=e249]:
                - generic [ref=e252]: Mark
            - row "232733 Naomi_Konopelski94@gmail.com Todd Yundt Mark" [ref=e253]:
              - gridcell "232733" [ref=e254]
              - gridcell "Naomi_Konopelski94@gmail.com" [ref=e255]:
                - generic [ref=e258]: Naomi_Konopelski94@gmail.com
              - gridcell "Todd Yundt" [ref=e259]:
                - generic [ref=e262]: Todd Yundt
              - gridcell [ref=e263]
              - gridcell [ref=e267]
              - gridcell [ref=e271]
              - gridcell [ref=e275]
              - gridcell "Mark" [ref=e279]:
                - generic [ref=e282]: Mark
            - row "232734 Eric_Schaden60@gmail.com Samir Hills Mark" [ref=e283]:
              - gridcell "232734" [ref=e284]
              - gridcell "Eric_Schaden60@gmail.com" [ref=e285]:
                - generic [ref=e288]: Eric_Schaden60@gmail.com
              - gridcell "Samir Hills" [ref=e289]:
                - generic [ref=e292]: Samir Hills
              - gridcell [ref=e293]
              - gridcell [ref=e297]
              - gridcell [ref=e301]
              - gridcell [ref=e305]
              - gridcell "Mark" [ref=e309]:
                - generic [ref=e312]: Mark
            - row "116677 test3_automation@firstduesizeup.com Fire Department Admin - Test3q 2026e1001, Acadian Ambulance (LA), ACDT, Adell-Whitt VFD TX, Ajay... Click to show more content" [ref=e313]:
              - gridcell "116677" [ref=e314]
              - gridcell "test3_automation@firstduesizeup.com" [ref=e315]:
                - generic [ref=e318]: test3_automation@firstduesizeup.com
              - gridcell "Fire Department Admin - Test3q" [ref=e319]:
                - generic [ref=e322]: Fire Department Admin - Test3q
              - gridcell [ref=e323]
              - gridcell [ref=e327]
              - gridcell [ref=e331]
              - gridcell [ref=e335]
              - gridcell "2026e1001, Acadian Ambulance (LA), ACDT, Adell-Whitt VFD TX, Ajay... Click to show more content" [ref=e339]:
                - generic [ref=e341]:
                  - generic [ref=e342]: 2026e1001, Acadian Ambulance (LA), ACDT, Adell-Whitt VFD TX, Ajay...
                  - button "Click to show more content" [ref=e343] [cursor=pointer]
            - row "229806 Omer_Senger@gmail.com Abel Olson Mark" [ref=e345]:
              - gridcell "229806" [ref=e346]
              - gridcell "Omer_Senger@gmail.com" [ref=e347]:
                - generic [ref=e350]: Omer_Senger@gmail.com
              - gridcell "Abel Olson" [ref=e351]:
                - generic [ref=e354]: Abel Olson
              - gridcell [ref=e355]
              - gridcell [ref=e359]
              - gridcell [ref=e363]
              - gridcell [ref=e367]
              - gridcell "Mark" [ref=e371]:
                - generic [ref=e374]: Mark
            - row "229819 Sigrid_Kunde@gmail.com Annie McDermott Mark" [ref=e375]:
              - gridcell "229819" [ref=e376]
              - gridcell "Sigrid_Kunde@gmail.com" [ref=e377]:
                - generic [ref=e380]: Sigrid_Kunde@gmail.com
              - gridcell "Annie McDermott" [ref=e381]:
                - generic [ref=e384]: Annie McDermott
              - gridcell [ref=e385]
              - gridcell [ref=e389]
              - gridcell [ref=e393]
              - gridcell [ref=e397]
              - gridcell "Mark" [ref=e401]:
                - generic [ref=e404]: Mark
            - row "229834 Darrion.Weber59@gmail.com Newton Dietrich Mark" [ref=e405]:
              - gridcell "229834" [ref=e406]
              - gridcell "Darrion.Weber59@gmail.com" [ref=e407]:
                - generic [ref=e410]: Darrion.Weber59@gmail.com
              - gridcell "Newton Dietrich" [ref=e411]:
                - generic [ref=e414]: Newton Dietrich
              - gridcell [ref=e415]
              - gridcell [ref=e419]
              - gridcell [ref=e423]
              - gridcell [ref=e427]
              - gridcell "Mark" [ref=e431]:
                - generic [ref=e434]: Mark
            - row "230390 Maureen.Bartoletti89@gmail.com Furman Lubowitz Mark" [ref=e435]:
              - gridcell "230390" [ref=e436]
              - gridcell "Maureen.Bartoletti89@gmail.com" [ref=e437]:
                - generic [ref=e440]: Maureen.Bartoletti89@gmail.com
              - gridcell "Furman Lubowitz" [ref=e441]:
                - generic [ref=e444]: Furman Lubowitz
              - gridcell [ref=e445]
              - gridcell [ref=e449]
              - gridcell [ref=e453]
              - gridcell [ref=e457]
              - gridcell "Mark" [ref=e461]:
                - generic [ref=e464]: Mark
          - rowgroup [ref=e465]:
            - row "Edit Delete More options" [ref=e466]:
              - gridcell "Edit Delete More options" [ref=e467]:
                - generic [ref=e468]:
                  - button "Edit" [ref=e469] [cursor=pointer]
                  - button "Delete" [ref=e471] [cursor=pointer]
                  - generic "More options" [ref=e474]:
                    - button "Open actions menu" [ref=e475] [cursor=pointer]
            - row "Edit Delete More options" [ref=e477]:
              - gridcell "Edit Delete More options" [ref=e478]:
                - generic [ref=e479]:
                  - button "Edit" [ref=e480] [cursor=pointer]
                  - button "Delete" [ref=e482] [cursor=pointer]
                  - generic "More options" [ref=e485]:
                    - button "Open actions menu" [ref=e486] [cursor=pointer]
            - row "Edit Delete More options" [ref=e488]:
              - gridcell "Edit Delete More options" [ref=e489]:
                - generic [ref=e490]:
                  - button "Edit" [ref=e491] [cursor=pointer]
                  - button "Delete" [ref=e493] [cursor=pointer]
                  - generic "More options" [ref=e496]:
                    - button "Open actions menu" [ref=e497] [cursor=pointer]
            - row "Edit Delete More options" [ref=e499]:
              - gridcell "Edit Delete More options" [ref=e500]:
                - generic [ref=e501]:
                  - button "Edit" [ref=e502] [cursor=pointer]
                  - button "Delete" [ref=e504] [cursor=pointer]
                  - generic "More options" [ref=e507]:
                    - button "Open actions menu" [ref=e508] [cursor=pointer]
            - row "Edit Delete More options" [ref=e510]:
              - gridcell "Edit Delete More options" [ref=e511]:
                - generic [ref=e512]:
                  - button "Edit" [ref=e513] [cursor=pointer]
                  - button "Delete" [ref=e515] [cursor=pointer]
                  - generic "More options" [ref=e518]:
                    - button "Open actions menu" [ref=e519] [cursor=pointer]
            - row "Edit Delete More options" [ref=e521]:
              - gridcell "Edit Delete More options" [ref=e522]:
                - generic [ref=e523]:
                  - button "Edit" [ref=e524] [cursor=pointer]
                  - button "Delete" [ref=e526] [cursor=pointer]
                  - generic "More options" [ref=e529]:
                    - button "Open actions menu" [ref=e530] [cursor=pointer]
            - row "Edit Delete More options" [ref=e532]:
              - gridcell "Edit Delete More options" [ref=e533]:
                - generic [ref=e534]:
                  - button "Edit" [ref=e535] [cursor=pointer]
                  - button "Delete" [ref=e537] [cursor=pointer]
                  - generic "More options" [ref=e540]:
                    - button "Open actions menu" [ref=e541] [cursor=pointer]
            - row "Edit Delete More options" [ref=e543]:
              - gridcell "Edit Delete More options" [ref=e544]:
                - generic [ref=e545]:
                  - button "Edit" [ref=e546] [cursor=pointer]
                  - button "Delete" [ref=e548] [cursor=pointer]
                  - generic "More options" [ref=e551]:
                    - button "Open actions menu" [ref=e552] [cursor=pointer]
            - row "Edit Delete More options" [ref=e554]:
              - gridcell "Edit Delete More options" [ref=e555]:
                - generic [ref=e556]:
                  - button "Edit" [ref=e557] [cursor=pointer]
                  - button "Delete" [ref=e559] [cursor=pointer]
                  - generic "More options" [ref=e562]:
                    - button "Open actions menu" [ref=e563] [cursor=pointer]
            - row "Edit Delete More options" [ref=e565]:
              - gridcell "Edit Delete More options" [ref=e566]:
                - generic [ref=e567]:
                  - button "Edit" [ref=e568] [cursor=pointer]
                  - button "Delete" [ref=e570] [cursor=pointer]
                  - generic "More options" [ref=e573]:
                    - button "Open actions menu" [ref=e574] [cursor=pointer]
            - row "Edit Delete More options" [ref=e576]:
              - gridcell "Edit Delete More options" [ref=e577]:
                - generic [ref=e578]:
                  - button "Edit" [ref=e579] [cursor=pointer]
                  - button "Delete" [ref=e581] [cursor=pointer]
                  - generic "More options" [ref=e584]:
                    - button "Open actions menu" [ref=e585] [cursor=pointer]
          - rowgroup
          - rowgroup
          - rowgroup
          - rowgroup
          - rowgroup
          - rowgroup
          - rowgroup
          - rowgroup
          - rowgroup
        - generic [ref=e596]:
          - generic [ref=e597]: Showing 1 to 20 of 157 records
          - generic [ref=e598]: Page 1 of 8
          - generic "More options" [ref=e600]:
            - button "Select page size" [ref=e601] [cursor=pointer]: "Page size: 20"
          - button "Download CSV" [ref=e603] [cursor=pointer]
          - generic [ref=e605]:
            - button "Go to the previous page" [disabled] [ref=e606]: Previous
            - button "Go to the next page" [ref=e608] [cursor=pointer]: Next
  - contentinfo [ref=e610]: © 2026 First Due
  - button "Chat" [ref=e611] [cursor=pointer]
```

# Test source

```ts
  1  | import type { Actor } from '@/framework';
  2  | import { Task } from '@/framework';
  3  | import { BrowseTheWeb } from '@/framework/abilities/BrowseTheWeb';
  4  | import { clickPinnedGridEditForRow } from '../utils/clickPinnedGridEditForRow';
  5  | 
  6  | export class TogglePersonnelRecordForUserTask extends Task {
  7  |   private constructor(
  8  |     private readonly userQuery: string,
  9  |     private readonly enabled: boolean,
  10 |   ) {
  11 |     super();
  12 |   }
  13 | 
  14 |   static enable(userQuery: string): TogglePersonnelRecordForUserTask {
  15 |     return new TogglePersonnelRecordForUserTask(userQuery, true);
  16 |   }
  17 | 
  18 |   static disable(userQuery: string): TogglePersonnelRecordForUserTask {
  19 |     return new TogglePersonnelRecordForUserTask(userQuery, false);
  20 |   }
  21 | 
  22 |   describeAction(): string {
  23 |     return `${this.enabled ? 'Enable' : 'Disable'} Personnel Record for "${this.userQuery}"`;
  24 |   }
  25 | 
  26 |   async performAs(actor: Actor): Promise<void> {
  27 |     const { page } = actor.abilityTo(BrowseTheWeb);
  28 | 
  29 |     const expand = page.getByRole('button', { name: /Expand search input|Open search/i });
  30 |     if (await expand.isVisible().catch(() => false)) {
  31 |       await expand.click();
  32 |     }
  33 | 
  34 |     const search = page.getByPlaceholder(/Search/i)
  35 |       .or(page.getByRole('textbox', { name: /Search/i }))
  36 |       .or(page.getByRole('searchbox'))
  37 |       .first();
  38 |     await search.waitFor({ state: 'visible', timeout: 15_000 });
  39 |     await search.fill(this.userQuery);
  40 |     await search.press('Enter');
  41 | 
  42 |     const namedRow = page.getByRole('row', { name: new RegExp(this.userQuery, 'i') }).first();
> 43 |     await namedRow.waitFor({ state: 'visible', timeout: 30_000 });
     |                    ^ TimeoutError: locator.waitFor: Timeout 30000ms exceeded.
  44 |     await namedRow.scrollIntoViewIfNeeded();
  45 |     await clickPinnedGridEditForRow(page, this.userQuery);
  46 | 
  47 |     const toggle = page.getByRole('switch', { name: /Personnel [Rr]ecord|Create personnel/i })
  48 |       .or(page.getByRole('checkbox', { name: /Personnel [Rr]ecord|Create personnel/i }))
  49 |       .or(page.locator('label').filter({ hasText: /Personnel record/i }).locator('..').getByRole('switch'))
  50 |       .or(page.locator('label').filter({ hasText: /Personnel [Rr]ecord/i }).locator('input, [role="switch"]'))
  51 |       .first();
  52 | 
  53 |     await toggle.waitFor({ state: 'visible', timeout: 20_000 });
  54 |     const isChecked = await toggle.isChecked().catch(async () => {
  55 |       const ariaChecked = await toggle.getAttribute('aria-checked');
  56 |       return ariaChecked === 'true';
  57 |     });
  58 | 
  59 |     if (isChecked !== this.enabled) {
  60 |       await toggle.click();
  61 |     }
  62 | 
  63 |     await page.getByRole('button', { name: /^Save$/i }).click();
  64 |     await page.waitForLoadState('domcontentloaded');
  65 |     // Users list should reload after save
  66 |     await page.getByRole('button', { name: /Add User/i })
  67 |       .or(page.getByText(/^Users$/i))
  68 |       .first()
  69 |       .waitFor({ state: 'visible', timeout: 30_000 })
  70 |       .catch(() => undefined);
  71 |   }
  72 | }
  73 | 
```