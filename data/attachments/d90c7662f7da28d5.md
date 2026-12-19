# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: training-setup/categories/C21852434-verify-deactivate-delete-confirmation-cancel-and-bulk-delete-affordance-on-category-rows.spec.ts >> Training setup categories >> @smoke @regression C21852434: Verify deactivate, delete confirmation cancel, and bulk delete affordance on category rows
- Location: src/tests/training-setup/categories/C21852434-verify-deactivate-delete-confirmation-cancel-and-bulk-delete-affordance-on-category-rows.spec.ts:23:7

# Error details

```
TimeoutError: locator.click: Timeout 10000ms exceeded.
Call log:
  - waiting for locator('role=treegrid').locator('[aria-label="Grid body"i]').locator('role=checkbox').first()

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
        - button "Collapse section menu" [ref=e15] [cursor=pointer]
        - generic [ref=e17]: Training Setup
        - button "Help" [ref=e23] [cursor=pointer]
      - generic [ref=e25]:
        - complementary [ref=e26]:
          - menu [ref=e30]:
            - menuitem "Settings" [ref=e31] [cursor=pointer]:
              - generic [ref=e36]: Settings
            - menuitem "Notifications" [ref=e37] [cursor=pointer]:
              - generic [ref=e42]: Notifications
            - menuitem "Categories" [ref=e43] [cursor=pointer]:
              - generic [ref=e48]: Categories
            - menuitem "Topics" [ref=e49] [cursor=pointer]:
              - generic [ref=e54]: Topics
            - menuitem "List Configuration" [ref=e55] [cursor=pointer]:
              - generic [ref=e60]: List Configuration
            - menuitem "Standards" [ref=e61] [cursor=pointer]:
              - generic [ref=e66]: Standards
            - menuitem "Field Management" [ref=e67] [cursor=pointer]:
              - generic [ref=e72]: Field Management
            - menuitem "Training Import" [ref=e73] [cursor=pointer]:
              - generic [ref=e78]: Training Import
            - menuitem "Instructor Management" [ref=e79] [cursor=pointer]:
              - generic [ref=e84]: Instructor Management
            - menuitem "Import CTC" [ref=e85] [cursor=pointer]:
              - generic [ref=e90]: Import CTC
        - generic [ref=e94]:
          - generic [ref=e96]:
            - heading "Categories" [level=2] [ref=e100]
            - button "Import Categories" [ref=e101] [cursor=pointer]: Import Categories
            - button "Add Category" [ref=e103] [cursor=pointer]: Add Category
          - generic [ref=e107]:
            - search [ref=e110]:
              - generic [ref=e111]:
                - button "Open Filters" [ref=e112] [cursor=pointer]: Filter
                - generic "More options" [ref=e115]:
                  - button "Open Columns Menu" [ref=e116] [cursor=pointer]: Columns
              - button "Expand search input" [ref=e119] [cursor=pointer]
            - generic [ref=e122]:
              - generic [ref=e123]: Press SPACE to select this row.
              - treegrid [ref=e124]:
                - rowgroup [ref=e125]:
                  - row "Select" [ref=e126]:
                    - columnheader "Select" [ref=e127]:
                      - checkbox [ref=e129] [cursor=pointer]
                      - generic [ref=e130]: Select
                - rowgroup [ref=e131]:
                  - row "Name Created At Created By Associated Topics Associated Courses Show tooltip" [ref=e132]:
                    - columnheader "Name" [ref=e133]:
                      - generic [ref=e135] [cursor=pointer]: Name
                    - columnheader "Created At" [ref=e136]:
                      - generic [ref=e138] [cursor=pointer]: Created At
                    - columnheader "Created By" [ref=e139]:
                      - generic [ref=e141] [cursor=pointer]: Created By
                    - columnheader "Associated Topics" [ref=e142]:
                      - generic [ref=e144]: Associated Topics
                    - columnheader "Associated Courses Show tooltip" [ref=e145]:
                      - generic [ref=e147]:
                        - columnheader "Associated Courses" [ref=e148]
                        - button "Show tooltip" [ref=e150]
                - rowgroup [ref=e152]:
                  - row "Expand Actions" [ref=e153]:
                    - columnheader "Expand Actions" [ref=e154]:
                      - button "Expand" [ref=e155] [cursor=pointer]
                      - generic [ref=e157]: Actions
                - rowgroup [ref=e158]:
                  - row "Press Space to toggle row selection (unchecked)" [ref=e159]:
                    - gridcell "Press Space to toggle row selection (unchecked)" [ref=e160]:
                      - checkbox "Press Space to toggle row selection (unchecked)" [ref=e161] [cursor=pointer]
                  - row "Press Space to toggle row selection (unchecked)" [ref=e162]:
                    - gridcell "Press Space to toggle row selection (unchecked)" [ref=e163]:
                      - checkbox "Press Space to toggle row selection (unchecked)" [ref=e164] [cursor=pointer]
                  - row "Press Space to toggle row selection (unchecked)" [ref=e165]:
                    - gridcell "Press Space to toggle row selection (unchecked)" [ref=e166]:
                      - checkbox "Press Space to toggle row selection (unchecked)" [ref=e167] [cursor=pointer]
                  - row "Press Space to toggle row selection (unchecked)" [ref=e168]:
                    - gridcell "Press Space to toggle row selection (unchecked)" [ref=e169]:
                      - checkbox "Press Space to toggle row selection (unchecked)" [ref=e170] [cursor=pointer]
                  - row "Press Space to toggle row selection (unchecked)" [ref=e171]:
                    - gridcell "Press Space to toggle row selection (unchecked)" [ref=e172]:
                      - checkbox "Press Space to toggle row selection (unchecked)" [ref=e173] [cursor=pointer]
                  - row "Press Space to toggle row selection (unchecked)" [ref=e174]:
                    - gridcell "Press Space to toggle row selection (unchecked)" [ref=e175]:
                      - checkbox "Press Space to toggle row selection (unchecked)" [ref=e176] [cursor=pointer]
                  - row "Press Space to toggle row selection (unchecked)" [ref=e177]:
                    - gridcell "Press Space to toggle row selection (unchecked)" [ref=e178]:
                      - checkbox "Press Space to toggle row selection (unchecked)" [ref=e179] [cursor=pointer]
                  - row "Press Space to toggle row selection (unchecked)" [ref=e180]:
                    - gridcell "Press Space to toggle row selection (unchecked)" [ref=e181]:
                      - checkbox "Press Space to toggle row selection (unchecked)" [ref=e182] [cursor=pointer]
                  - row "Press Space to toggle row selection (unchecked)" [ref=e183]:
                    - gridcell "Press Space to toggle row selection (unchecked)" [ref=e184]:
                      - checkbox "Press Space to toggle row selection (unchecked)" [ref=e185] [cursor=pointer]
                  - row "Press Space to toggle row selection (unchecked)" [ref=e186]:
                    - gridcell "Press Space to toggle row selection (unchecked)" [ref=e187]:
                      - checkbox "Press Space to toggle row selection (unchecked)" [ref=e188] [cursor=pointer]
                  - row "Press Space to toggle row selection (unchecked)" [ref=e189]:
                    - gridcell "Press Space to toggle row selection (unchecked)" [ref=e190]:
                      - checkbox "Press Space to toggle row selection (unchecked)" [ref=e191] [cursor=pointer]
                  - row "Press Space to toggle row selection (unchecked)" [ref=e192]:
                    - gridcell "Press Space to toggle row selection (unchecked)" [ref=e193]:
                      - checkbox "Press Space to toggle row selection (unchecked)" [ref=e194] [cursor=pointer]
                  - row "Press Space to toggle row selection (unchecked)" [ref=e195]:
                    - gridcell "Press Space to toggle row selection (unchecked)" [ref=e196]:
                      - checkbox "Press Space to toggle row selection (unchecked)" [ref=e197] [cursor=pointer]
                  - row "Press Space to toggle row selection (unchecked)" [ref=e198]:
                    - gridcell "Press Space to toggle row selection (unchecked)" [ref=e199]:
                      - checkbox "Press Space to toggle row selection (unchecked)" [ref=e200] [cursor=pointer]
                  - row "Press Space to toggle row selection (unchecked)" [ref=e201]:
                    - gridcell "Press Space to toggle row selection (unchecked)" [ref=e202]:
                      - checkbox "Press Space to toggle row selection (unchecked)" [ref=e203] [cursor=pointer]
                  - row "Press Space to toggle row selection (unchecked)" [ref=e204]:
                    - gridcell "Press Space to toggle row selection (unchecked)" [ref=e205]:
                      - checkbox "Press Space to toggle row selection (unchecked)" [ref=e206] [cursor=pointer]
                  - row "Press Space to toggle row selection (unchecked)" [ref=e207]:
                    - gridcell "Press Space to toggle row selection (unchecked)" [ref=e208]:
                      - checkbox "Press Space to toggle row selection (unchecked)" [ref=e209] [cursor=pointer]
                  - row "Press Space to toggle row selection (unchecked)" [ref=e210]:
                    - gridcell "Press Space to toggle row selection (unchecked)" [ref=e211]:
                      - checkbox "Press Space to toggle row selection (unchecked)" [ref=e212] [cursor=pointer]
                  - row "Press Space to toggle row selection (unchecked)" [ref=e213]:
                    - gridcell "Press Space to toggle row selection (unchecked)" [ref=e214]:
                      - checkbox "Press Space to toggle row selection (unchecked)" [ref=e215] [cursor=pointer]
                  - row "Press Space to toggle row selection (unchecked)" [ref=e216]:
                    - gridcell "Press Space to toggle row selection (unchecked)" [ref=e217]:
                      - checkbox "Press Space to toggle row selection (unchecked)" [ref=e218] [cursor=pointer]
                - rowgroup "Grid columns" [ref=e219]:
                  - row "A1 - Copy 09/04/2026 A1" [ref=e220]:
                    - gridcell "A1 - Copy" [ref=e221]
                    - gridcell "09/04/2026" [ref=e222]
                    - gridcell [ref=e223]
                    - gridcell [ref=e224]
                    - gridcell "A1" [ref=e225]
                  - row "Ankunding, Boyer and King Generic Toys 11/15/2026 Mark Bark" [ref=e226]:
                    - gridcell "Ankunding, Boyer and King Generic Toys" [ref=e227]
                    - gridcell "11/15/2026" [ref=e228]
                    - gridcell "Mark Bark" [ref=e229]
                    - gridcell [ref=e230]
                    - gridcell [ref=e231]
                  - row "Ankunding, Boyer and King Licensed Movies 11/15/2026 Mark Bark" [ref=e232]:
                    - gridcell "Ankunding, Boyer and King Licensed Movies" [ref=e233]
                    - gridcell "11/15/2026" [ref=e234]
                    - gridcell "Mark Bark" [ref=e235]
                    - gridcell [ref=e236]
                    - gridcell [ref=e237]
                  - row "Aufderhar - Ferry-Hyatt Fantastic Industrial 12/07/2026 Mark Bark" [ref=e238]:
                    - gridcell "Aufderhar - Ferry-Hyatt Fantastic Industrial" [ref=e239]
                    - gridcell "12/07/2026" [ref=e240]
                    - gridcell "Mark Bark" [ref=e241]
                    - gridcell [ref=e242]
                    - gridcell [ref=e243]
                  - row "Aufderhar - Ferry-Hyatt Unbranded Clothing 12/07/2026 Mark Bark" [ref=e244]:
                    - gridcell "Aufderhar - Ferry-Hyatt Unbranded Clothing" [ref=e245]
                    - gridcell "12/07/2026" [ref=e246]
                    - gridcell "Mark Bark" [ref=e247]
                    - gridcell [ref=e248]
                    - gridcell [ref=e249]
                  - row "AutoCat-1788514314138 09/04/2026 Mark Bark C" [ref=e250]:
                    - gridcell "AutoCat-1788514314138" [ref=e251]
                    - gridcell "09/04/2026" [ref=e252]
                    - gridcell "Mark Bark" [ref=e253]
                    - gridcell [ref=e254]
                    - gridcell "C" [ref=e255]
                  - row "AutoCat-1788514449796 09/04/2026 Mark Bark TOP ALL" [ref=e256]:
                    - gridcell "AutoCat-1788514449796" [ref=e257]
                    - gridcell "09/04/2026" [ref=e258]
                    - gridcell "Mark Bark" [ref=e259]
                    - gridcell "TOP" [ref=e260]
                    - gridcell "ALL" [ref=e261]
                  - row "AutoCat-1788587265808 09/05/2026 Mark Bark" [ref=e262]:
                    - gridcell "AutoCat-1788587265808" [ref=e263]
                    - gridcell "09/05/2026" [ref=e264]
                    - gridcell "Mark Bark" [ref=e265]
                    - gridcell [ref=e266]
                    - gridcell [ref=e267]
                  - row "AutoCat-1788587275816 09/05/2026 Mark Bark" [ref=e268]:
                    - gridcell "AutoCat-1788587275816" [ref=e269]
                    - gridcell "09/05/2026" [ref=e270]
                    - gridcell "Mark Bark" [ref=e271]
                    - gridcell [ref=e272]
                    - gridcell [ref=e273]
                  - row "AutoCat-1788674128507 09/06/2026 Mark Bark" [ref=e274]:
                    - gridcell "AutoCat-1788674128507" [ref=e275]
                    - gridcell "09/06/2026" [ref=e276]
                    - gridcell "Mark Bark" [ref=e277]
                    - gridcell [ref=e278]
                    - gridcell [ref=e279]
                  - row "AutoCat-1788674138858 09/06/2026 Mark Bark" [ref=e280]:
                    - gridcell "AutoCat-1788674138858" [ref=e281]
                    - gridcell "09/06/2026" [ref=e282]
                    - gridcell "Mark Bark" [ref=e283]
                    - gridcell [ref=e284]
                    - gridcell [ref=e285]
                  - row "AutoCat-1788760906980 09/07/2026 Mark Bark" [ref=e286]:
                    - gridcell "AutoCat-1788760906980" [ref=e287]
                    - gridcell "09/07/2026" [ref=e288]
                    - gridcell "Mark Bark" [ref=e289]
                    - gridcell [ref=e290]
                    - gridcell [ref=e291]
                  - row "AutoCat-1788760931336 09/07/2026 Mark Bark" [ref=e292]:
                    - gridcell "AutoCat-1788760931336" [ref=e293]
                    - gridcell "09/07/2026" [ref=e294]
                    - gridcell "Mark Bark" [ref=e295]
                    - gridcell [ref=e296]
                    - gridcell [ref=e297]
                  - row "AutoCat-1788792733626 09/07/2026 Mark Bark" [ref=e298]:
                    - gridcell "AutoCat-1788792733626" [ref=e299]
                    - gridcell "09/07/2026" [ref=e300]
                    - gridcell "Mark Bark" [ref=e301]
                    - gridcell [ref=e302]
                    - gridcell [ref=e303]
                  - row "AutoCat-1788792739650 09/07/2026 Mark Bark" [ref=e304]:
                    - gridcell "AutoCat-1788792739650" [ref=e305]
                    - gridcell "09/07/2026" [ref=e306]
                    - gridcell "Mark Bark" [ref=e307]
                    - gridcell [ref=e308]
                    - gridcell [ref=e309]
                  - row "AutoCat-1788846164382 09/08/2026 Mark Bark" [ref=e310]:
                    - gridcell "AutoCat-1788846164382" [ref=e311]
                    - gridcell "09/08/2026" [ref=e312]
                    - gridcell "Mark Bark" [ref=e313]
                    - gridcell [ref=e314]
                    - gridcell [ref=e315]
                  - row "AutoCat-1788846177826 09/08/2026 Mark Bark" [ref=e316]:
                    - gridcell "AutoCat-1788846177826" [ref=e317]
                    - gridcell "09/08/2026" [ref=e318]
                    - gridcell "Mark Bark" [ref=e319]
                    - gridcell [ref=e320]
                    - gridcell [ref=e321]
                  - row "AutoCat-1788932459196 09/09/2026 Mark Bark" [ref=e322]:
                    - gridcell "AutoCat-1788932459196" [ref=e323]
                    - gridcell "09/09/2026" [ref=e324]
                    - gridcell "Mark Bark" [ref=e325]
                    - gridcell [ref=e326]
                    - gridcell [ref=e327]
                  - row "AutoCat-1788932469255 09/09/2026 Mark Bark" [ref=e328]:
                    - gridcell "AutoCat-1788932469255" [ref=e329]
                    - gridcell "09/09/2026" [ref=e330]
                    - gridcell "Mark Bark" [ref=e331]
                    - gridcell [ref=e332]
                    - gridcell [ref=e333]
                  - row "AutoCat-1789019017402 09/10/2026 Mark Bark" [ref=e334]:
                    - gridcell "AutoCat-1789019017402" [ref=e335]
                    - gridcell "09/10/2026" [ref=e336]
                    - gridcell "Mark Bark" [ref=e337]
                    - gridcell [ref=e338]
                    - gridcell [ref=e339]
                - rowgroup [ref=e340]:
                  - row "Edit Deactivate Delete" [ref=e341]:
                    - gridcell "Edit Deactivate Delete" [ref=e342]:
                      - generic [ref=e343]:
                        - button "Edit" [ref=e344] [cursor=pointer]
                        - button "Deactivate" [ref=e346] [cursor=pointer]
                        - button "Delete" [active] [ref=e348] [cursor=pointer]
                  - row "Edit Deactivate Delete" [ref=e350]:
                    - gridcell "Edit Deactivate Delete" [ref=e351]:
                      - generic [ref=e352]:
                        - button "Edit" [ref=e353] [cursor=pointer]
                        - button "Deactivate" [ref=e355] [cursor=pointer]
                        - button "Delete" [ref=e357] [cursor=pointer]
                  - row "Edit Deactivate Delete" [ref=e359]:
                    - gridcell "Edit Deactivate Delete" [ref=e360]:
                      - generic [ref=e361]:
                        - button "Edit" [ref=e362] [cursor=pointer]
                        - button "Deactivate" [ref=e364] [cursor=pointer]
                        - button "Delete" [ref=e366] [cursor=pointer]
                  - row "Edit Deactivate Delete" [ref=e368]:
                    - gridcell "Edit Deactivate Delete" [ref=e369]:
                      - generic [ref=e370]:
                        - button "Edit" [ref=e371] [cursor=pointer]
                        - button "Deactivate" [ref=e373] [cursor=pointer]
                        - button "Delete" [ref=e375] [cursor=pointer]
                  - row "Edit Deactivate Delete" [ref=e377]:
                    - gridcell "Edit Deactivate Delete" [ref=e378]:
                      - generic [ref=e379]:
                        - button "Edit" [ref=e380] [cursor=pointer]
                        - button "Deactivate" [ref=e382] [cursor=pointer]
                        - button "Delete" [ref=e384] [cursor=pointer]
                  - row "Edit Activate Delete" [ref=e386]:
                    - gridcell "Edit Activate Delete" [ref=e387]:
                      - generic [ref=e388]:
                        - button "Edit" [ref=e389] [cursor=pointer]
                        - button "Activate" [ref=e391] [cursor=pointer]
                        - button "Delete" [ref=e393] [cursor=pointer]
                  - row "Edit Deactivate Delete" [ref=e395]:
                    - gridcell "Edit Deactivate Delete" [ref=e396]:
                      - generic [ref=e397]:
                        - button "Edit" [ref=e398] [cursor=pointer]
                        - button "Deactivate" [ref=e400] [cursor=pointer]
                        - button "Delete" [ref=e402] [cursor=pointer]
                  - row "Edit Deactivate Delete" [ref=e404]:
                    - gridcell "Edit Deactivate Delete" [ref=e405]:
                      - generic [ref=e406]:
                        - button "Edit" [ref=e407] [cursor=pointer]
                        - button "Deactivate" [ref=e409] [cursor=pointer]
                        - button "Delete" [ref=e411] [cursor=pointer]
                  - row "Edit Deactivate Delete" [ref=e413]:
                    - gridcell "Edit Deactivate Delete" [ref=e414]:
                      - generic [ref=e415]:
                        - button "Edit" [ref=e416] [cursor=pointer]
                        - button "Deactivate" [ref=e418] [cursor=pointer]
                        - button "Delete" [ref=e420] [cursor=pointer]
                  - row "Edit Deactivate Delete" [ref=e422]:
                    - gridcell "Edit Deactivate Delete" [ref=e423]:
                      - generic [ref=e424]:
                        - button "Edit" [ref=e425] [cursor=pointer]
                        - button "Deactivate" [ref=e427] [cursor=pointer]
                        - button "Delete" [ref=e429] [cursor=pointer]
                  - row "Edit Deactivate Delete" [ref=e431]:
                    - gridcell "Edit Deactivate Delete" [ref=e432]:
                      - generic [ref=e433]:
                        - button "Edit" [ref=e434] [cursor=pointer]
                        - button "Deactivate" [ref=e436] [cursor=pointer]
                        - button "Delete" [ref=e438] [cursor=pointer]
                  - row "Edit Deactivate Delete" [ref=e440]:
                    - gridcell "Edit Deactivate Delete" [ref=e441]:
                      - generic [ref=e442]:
                        - button "Edit" [ref=e443] [cursor=pointer]
                        - button "Deactivate" [ref=e445] [cursor=pointer]
                        - button "Delete" [ref=e447] [cursor=pointer]
                  - row "Edit Deactivate Delete" [ref=e449]:
                    - gridcell "Edit Deactivate Delete" [ref=e450]:
                      - generic [ref=e451]:
                        - button "Edit" [ref=e452] [cursor=pointer]
                        - button "Deactivate" [ref=e454] [cursor=pointer]
                        - button "Delete" [ref=e456] [cursor=pointer]
                  - row "Edit Deactivate Delete" [ref=e458]:
                    - gridcell "Edit Deactivate Delete" [ref=e459]:
                      - generic [ref=e460]:
                        - button "Edit" [ref=e461] [cursor=pointer]
                        - button "Deactivate" [ref=e463] [cursor=pointer]
                        - button "Delete" [ref=e465] [cursor=pointer]
                  - row "Edit Deactivate Delete" [ref=e467]:
                    - gridcell "Edit Deactivate Delete" [ref=e468]:
                      - generic [ref=e469]:
                        - button "Edit" [ref=e470] [cursor=pointer]
                        - button "Deactivate" [ref=e472] [cursor=pointer]
                        - button "Delete" [ref=e474] [cursor=pointer]
                  - row "Edit Deactivate Delete" [ref=e476]:
                    - gridcell "Edit Deactivate Delete" [ref=e477]:
                      - generic [ref=e478]:
                        - button "Edit" [ref=e479] [cursor=pointer]
                        - button "Deactivate" [ref=e481] [cursor=pointer]
                        - button "Delete" [ref=e483] [cursor=pointer]
                  - row "Edit Deactivate Delete" [ref=e485]:
                    - gridcell "Edit Deactivate Delete" [ref=e486]:
                      - generic [ref=e487]:
                        - button "Edit" [ref=e488] [cursor=pointer]
                        - button "Deactivate" [ref=e490] [cursor=pointer]
                        - button "Delete" [ref=e492] [cursor=pointer]
                  - row "Edit Deactivate Delete" [ref=e494]:
                    - gridcell "Edit Deactivate Delete" [ref=e495]:
                      - generic [ref=e496]:
                        - button "Edit" [ref=e497] [cursor=pointer]
                        - button "Deactivate" [ref=e499] [cursor=pointer]
                        - button "Delete" [ref=e501] [cursor=pointer]
                  - row "Edit Deactivate Delete" [ref=e503]:
                    - gridcell "Edit Deactivate Delete" [ref=e504]:
                      - generic [ref=e505]:
                        - button "Edit" [ref=e506] [cursor=pointer]
                        - button "Deactivate" [ref=e508] [cursor=pointer]
                        - button "Delete" [ref=e510] [cursor=pointer]
                  - row "Edit Deactivate Delete" [ref=e512]:
                    - gridcell "Edit Deactivate Delete" [ref=e513]:
                      - generic [ref=e514]:
                        - button "Edit" [ref=e515] [cursor=pointer]
                        - button "Deactivate" [ref=e517] [cursor=pointer]
                        - button "Delete" [ref=e519] [cursor=pointer]
                - rowgroup
                - rowgroup
                - rowgroup
                - rowgroup
                - rowgroup
                - rowgroup
                - rowgroup
                - rowgroup
                - rowgroup
            - generic [ref=e527]:
              - generic [ref=e528]: Showing 1 to 20 of 698 records
              - generic [ref=e529]: Page 1 of 35
              - generic "More options" [ref=e531]:
                - button "Select page size" [ref=e532] [cursor=pointer]: "Page size: 20"
              - generic [ref=e534]:
                - button "Go to the previous page" [disabled] [ref=e535]: Previous
                - button "Go to the next page" [ref=e537] [cursor=pointer]: Next
  - contentinfo [ref=e539]: © 2026 First Due
  - button "Chat" [ref=e540] [cursor=pointer]
```

# Test source

```ts
  1  | import type { Actor } from '../Actor';
  2  | import { Interaction } from '../Interaction';
  3  | import type { Target } from '../Target';
  4  | import { resolveLocator } from '../Target';
  5  | import { BrowseTheWeb } from '../abilities/BrowseTheWeb';
  6  | 
  7  | export class Click extends Interaction {
  8  |   private constructor(
  9  |     private readonly target: Target | string,
  10 |     private readonly timeout?: number,
  11 |   ) {
  12 |     super();
  13 |   }
  14 | 
  15 |   static on(target: Target | string, timeout?: number): Click {
  16 |     return new Click(target, timeout);
  17 |   }
  18 | 
  19 |   describeAction(): string {
  20 |     const timeoutSuffix = this.timeout ? ` (timeout ${this.timeout}ms)` : '';
  21 |     return `Click ${Interaction.targetLabel(this.target)}${timeoutSuffix}`;
  22 |   }
  23 | 
  24 |   describeDebugDetails(): string | undefined {
  25 |     return Interaction.locatorDetail(this.target);
  26 |   }
  27 | 
  28 |   async performAs(actor: Actor): Promise<void> {
  29 |     const { page } = actor.abilityTo(BrowseTheWeb);
  30 | 
> 31 |     await page.locator(resolveLocator(this.target)).click({
     |                                                     ^ TimeoutError: locator.click: Timeout 10000ms exceeded.
  32 |       timeout: this.timeout,
  33 |     });
  34 |   }
  35 | }
  36 | 
```