# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: training-setup/categories/C21852435-verify-combined-filters-by-date-range-creator-active-status-topics-and-courses-refine-the-category-grid.spec.ts >> Training setup categories >> @regression C21852435: Verify combined filters by date range, creator, active status, topics, and courses refine the category grid
- Location: src/tests/training-setup/categories/C21852435-verify-combined-filters-by-date-range-creator-active-status-topics-and-courses-refine-the-category-grid.spec.ts:26:7

# Error details

```
TimeoutError: locator.waitFor: Timeout 60000ms exceeded.
Call log:
  - waiting for locator('text=Add Training Category') to be hidden
    122 × locator resolved to visible <h2 class="header__container__title-section__title-container__title"> Add Training Category </h2>

```

# Page snapshot

```yaml
- generic [active] [ref=e1]:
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
        - button [ref=e15] [cursor=pointer]
        - generic [ref=e17]: Training Setup
        - button [ref=e23] [cursor=pointer]
      - generic [ref=e25]:
        - complementary [ref=e26]:
          - menu [ref=e30]:
            - menuitem [ref=e31] [cursor=pointer]:
              - generic [ref=e36]: Settings
            - menuitem [ref=e37] [cursor=pointer]:
              - generic [ref=e42]: Notifications
            - menuitem [ref=e43] [cursor=pointer]:
              - generic [ref=e48]: Categories
            - menuitem [ref=e49] [cursor=pointer]:
              - generic [ref=e54]: Topics
            - menuitem [ref=e55] [cursor=pointer]:
              - generic [ref=e60]: List Configuration
            - menuitem [ref=e61] [cursor=pointer]:
              - generic [ref=e66]: Standards
            - menuitem [ref=e67] [cursor=pointer]:
              - generic [ref=e72]: Field Management
            - menuitem [ref=e73] [cursor=pointer]:
              - generic [ref=e78]: Training Import
            - menuitem [ref=e79] [cursor=pointer]:
              - generic [ref=e84]: Instructor Management
            - menuitem [ref=e85] [cursor=pointer]:
              - generic [ref=e90]: Import CTC
        - generic [ref=e94]:
          - generic [ref=e96]:
            - heading [level=2] [ref=e100]: Categories
            - button [ref=e101] [cursor=pointer]: Import Categories
            - button [ref=e103] [cursor=pointer]: Add Category
          - generic [ref=e107]:
            - search [ref=e110]:
              - generic [ref=e111]:
                - button [ref=e112] [cursor=pointer]: Filter
                - button [ref=e116] [cursor=pointer]: Columns
              - button [ref=e119] [cursor=pointer]
            - treegrid [ref=e124]:
              - rowgroup [ref=e125]:
                - row [ref=e126]:
                  - columnheader [ref=e127]:
                    - checkbox [ref=e129] [cursor=pointer]
                    - generic [ref=e130]: Select
              - rowgroup [ref=e131]:
                - row [ref=e132]:
                  - columnheader [ref=e133]:
                    - generic [ref=e135] [cursor=pointer]: Name
                  - columnheader [ref=e136]:
                    - generic [ref=e138] [cursor=pointer]: Created At
                  - columnheader [ref=e139]:
                    - generic [ref=e141] [cursor=pointer]: Created By
                  - columnheader [ref=e142]:
                    - generic [ref=e144]: Associated Topics
                  - columnheader [ref=e145]:
                    - generic [ref=e147]:
                      - columnheader [ref=e148]: Associated Courses
                      - button [ref=e150]
              - rowgroup [ref=e152]:
                - row [ref=e153]:
                  - columnheader [ref=e154]:
                    - button [ref=e155] [cursor=pointer]
                    - generic [ref=e157]: Actions
              - rowgroup [ref=e158]:
                - row [ref=e159]:
                  - gridcell [ref=e160]:
                    - checkbox [ref=e161] [cursor=pointer]
                - row [ref=e162]:
                  - gridcell [ref=e163]:
                    - checkbox [ref=e164] [cursor=pointer]
                - row [ref=e165]:
                  - gridcell [ref=e166]:
                    - checkbox [ref=e167] [cursor=pointer]
                - row [ref=e168]:
                  - gridcell [ref=e169]:
                    - checkbox [ref=e170] [cursor=pointer]
                - row [ref=e171]:
                  - gridcell [ref=e172]:
                    - checkbox [ref=e173] [cursor=pointer]
                - row [ref=e174]:
                  - gridcell [ref=e175]:
                    - checkbox [ref=e176] [cursor=pointer]
                - row [ref=e177]:
                  - gridcell [ref=e178]:
                    - checkbox [ref=e179] [cursor=pointer]
                - row [ref=e180]:
                  - gridcell [ref=e181]:
                    - checkbox [ref=e182] [cursor=pointer]
                - row [ref=e183]:
                  - gridcell [ref=e184]:
                    - checkbox [ref=e185] [cursor=pointer]
                - row [ref=e186]:
                  - gridcell [ref=e187]:
                    - checkbox [ref=e188] [cursor=pointer]
                - row [ref=e189]:
                  - gridcell [ref=e190]:
                    - checkbox [ref=e191] [cursor=pointer]
                - row [ref=e192]:
                  - gridcell [ref=e193]:
                    - checkbox [ref=e194] [cursor=pointer]
                - row [ref=e195]:
                  - gridcell [ref=e196]:
                    - checkbox [ref=e197] [cursor=pointer]
                - row [ref=e198]:
                  - gridcell [ref=e199]:
                    - checkbox [ref=e200] [cursor=pointer]
                - row [ref=e201]:
                  - gridcell [ref=e202]:
                    - checkbox [ref=e203] [cursor=pointer]
                - row [ref=e204]:
                  - gridcell [ref=e205]:
                    - checkbox [ref=e206] [cursor=pointer]
                - row [ref=e207]:
                  - gridcell [ref=e208]:
                    - checkbox [ref=e209] [cursor=pointer]
                - row [ref=e210]:
                  - gridcell [ref=e211]:
                    - checkbox [ref=e212] [cursor=pointer]
                - row [ref=e213]:
                  - gridcell [ref=e214]:
                    - checkbox [ref=e215] [cursor=pointer]
                - row [ref=e216]:
                  - gridcell [ref=e217]:
                    - checkbox [ref=e218] [cursor=pointer]
              - rowgroup [ref=e219]:
                - row [ref=e220]:
                  - gridcell [ref=e221]: A1 - Copy
                  - gridcell [ref=e222]: 09/04/2026
                  - gridcell [ref=e223]
                  - gridcell [ref=e224]
                  - gridcell [ref=e225]: A1
                - row [ref=e226]:
                  - gridcell [ref=e227]: Ankunding, Boyer and King Generic Toys
                  - gridcell [ref=e228]: 11/15/2026
                  - gridcell [ref=e229]: Mark Bark
                  - gridcell [ref=e230]
                  - gridcell [ref=e231]
                - row [ref=e232]:
                  - gridcell [ref=e233]: Ankunding, Boyer and King Licensed Movies
                  - gridcell [ref=e234]: 11/15/2026
                  - gridcell [ref=e235]: Mark Bark
                  - gridcell [ref=e236]
                  - gridcell [ref=e237]
                - row [ref=e238]:
                  - gridcell [ref=e239]: Aufderhar - Ferry-Hyatt Fantastic Industrial
                  - gridcell [ref=e240]: 12/07/2026
                  - gridcell [ref=e241]: Mark Bark
                  - gridcell [ref=e242]
                  - gridcell [ref=e243]
                - row [ref=e244]:
                  - gridcell [ref=e245]: Aufderhar - Ferry-Hyatt Unbranded Clothing
                  - gridcell [ref=e246]: 12/07/2026
                  - gridcell [ref=e247]: Mark Bark
                  - gridcell [ref=e248]
                  - gridcell [ref=e249]
                - row [ref=e250]:
                  - gridcell [ref=e251]: AutoCat-1788514314138
                  - gridcell [ref=e252]: 09/04/2026
                  - gridcell [ref=e253]: Mark Bark
                  - gridcell [ref=e254]
                  - gridcell [ref=e255]: C
                - row [ref=e256]:
                  - gridcell [ref=e257]: AutoCat-1788514449796
                  - gridcell [ref=e258]: 09/04/2026
                  - gridcell [ref=e259]: Mark Bark
                  - gridcell [ref=e260]: TOP
                  - gridcell [ref=e261]: ALL
                - row [ref=e262]:
                  - gridcell [ref=e263]: AutoCat-1788587265808
                  - gridcell [ref=e264]: 09/05/2026
                  - gridcell [ref=e265]: Mark Bark
                  - gridcell [ref=e266]
                  - gridcell [ref=e267]
                - row [ref=e268]:
                  - gridcell [ref=e269]: AutoCat-1788587275816
                  - gridcell [ref=e270]: 09/05/2026
                  - gridcell [ref=e271]: Mark Bark
                  - gridcell [ref=e272]
                  - gridcell [ref=e273]
                - row [ref=e274]:
                  - gridcell [ref=e275]: AutoCat-1788674128507
                  - gridcell [ref=e276]: 09/06/2026
                  - gridcell [ref=e277]: Mark Bark
                  - gridcell [ref=e278]
                  - gridcell [ref=e279]
                - row [ref=e280]:
                  - gridcell [ref=e281]: AutoCat-1788674138858
                  - gridcell [ref=e282]: 09/06/2026
                  - gridcell [ref=e283]: Mark Bark
                  - gridcell [ref=e284]
                  - gridcell [ref=e285]
                - row [ref=e286]:
                  - gridcell [ref=e287]: AutoCat-1788760906980
                  - gridcell [ref=e288]: 09/07/2026
                  - gridcell [ref=e289]: Mark Bark
                  - gridcell [ref=e290]
                  - gridcell [ref=e291]
                - row [ref=e292]:
                  - gridcell [ref=e293]: AutoCat-1788760931336
                  - gridcell [ref=e294]: 09/07/2026
                  - gridcell [ref=e295]: Mark Bark
                  - gridcell [ref=e296]
                  - gridcell [ref=e297]
                - row [ref=e298]:
                  - gridcell [ref=e299]: AutoCat-1788792733626
                  - gridcell [ref=e300]: 09/07/2026
                  - gridcell [ref=e301]: Mark Bark
                  - gridcell [ref=e302]
                  - gridcell [ref=e303]
                - row [ref=e304]:
                  - gridcell [ref=e305]: AutoCat-1788792739650
                  - gridcell [ref=e306]: 09/07/2026
                  - gridcell [ref=e307]: Mark Bark
                  - gridcell [ref=e308]
                  - gridcell [ref=e309]
                - row [ref=e310]:
                  - gridcell [ref=e311]: AutoCat-1788846164382
                  - gridcell [ref=e312]: 09/08/2026
                  - gridcell [ref=e313]: Mark Bark
                  - gridcell [ref=e314]
                  - gridcell [ref=e315]
                - row [ref=e316]:
                  - gridcell [ref=e317]: AutoCat-1788846177826
                  - gridcell [ref=e318]: 09/08/2026
                  - gridcell [ref=e319]: Mark Bark
                  - gridcell [ref=e320]
                  - gridcell [ref=e321]
                - row [ref=e322]:
                  - gridcell [ref=e323]: AutoCat-1788932459196
                  - gridcell [ref=e324]: 09/09/2026
                  - gridcell [ref=e325]: Mark Bark
                  - gridcell [ref=e326]
                  - gridcell [ref=e327]
                - row [ref=e328]:
                  - gridcell [ref=e329]: AutoCat-1788932469255
                  - gridcell [ref=e330]: 09/09/2026
                  - gridcell [ref=e331]: Mark Bark
                  - gridcell [ref=e332]
                  - gridcell [ref=e333]
                - row [ref=e334]:
                  - gridcell [ref=e335]: AutoCat-1789019017402
                  - gridcell [ref=e336]: 09/10/2026
                  - gridcell [ref=e337]: Mark Bark
                  - gridcell [ref=e338]
                  - gridcell [ref=e339]
              - rowgroup [ref=e340]:
                - row [ref=e341]:
                  - gridcell [ref=e342]:
                    - generic [ref=e343]:
                      - button [ref=e344] [cursor=pointer]
                      - button [ref=e346] [cursor=pointer]
                      - button [ref=e348] [cursor=pointer]
                - row [ref=e350]:
                  - gridcell [ref=e351]:
                    - generic [ref=e352]:
                      - button [ref=e353] [cursor=pointer]
                      - button [ref=e355] [cursor=pointer]
                      - button [ref=e357] [cursor=pointer]
                - row [ref=e359]:
                  - gridcell [ref=e360]:
                    - generic [ref=e361]:
                      - button [ref=e362] [cursor=pointer]
                      - button [ref=e364] [cursor=pointer]
                      - button [ref=e366] [cursor=pointer]
                - row [ref=e368]:
                  - gridcell [ref=e369]:
                    - generic [ref=e370]:
                      - button [ref=e371] [cursor=pointer]
                      - button [ref=e373] [cursor=pointer]
                      - button [ref=e375] [cursor=pointer]
                - row [ref=e377]:
                  - gridcell [ref=e378]:
                    - generic [ref=e379]:
                      - button [ref=e380] [cursor=pointer]
                      - button [ref=e382] [cursor=pointer]
                      - button [ref=e384] [cursor=pointer]
                - row [ref=e386]:
                  - gridcell [ref=e387]:
                    - generic [ref=e388]:
                      - button [ref=e389] [cursor=pointer]
                      - button [ref=e391] [cursor=pointer]
                      - button [ref=e393] [cursor=pointer]
                - row [ref=e395]:
                  - gridcell [ref=e396]:
                    - generic [ref=e397]:
                      - button [ref=e398] [cursor=pointer]
                      - button [ref=e400] [cursor=pointer]
                      - button [ref=e402] [cursor=pointer]
                - row [ref=e404]:
                  - gridcell [ref=e405]:
                    - generic [ref=e406]:
                      - button [ref=e407] [cursor=pointer]
                      - button [ref=e409] [cursor=pointer]
                      - button [ref=e411] [cursor=pointer]
                - row [ref=e413]:
                  - gridcell [ref=e414]:
                    - generic [ref=e415]:
                      - button [ref=e416] [cursor=pointer]
                      - button [ref=e418] [cursor=pointer]
                      - button [ref=e420] [cursor=pointer]
                - row [ref=e422]:
                  - gridcell [ref=e423]:
                    - generic [ref=e424]:
                      - button [ref=e425] [cursor=pointer]
                      - button [ref=e427] [cursor=pointer]
                      - button [ref=e429] [cursor=pointer]
                - row [ref=e431]:
                  - gridcell [ref=e432]:
                    - generic [ref=e433]:
                      - button [ref=e434] [cursor=pointer]
                      - button [ref=e436] [cursor=pointer]
                      - button [ref=e438] [cursor=pointer]
                - row [ref=e440]:
                  - gridcell [ref=e441]:
                    - generic [ref=e442]:
                      - button [ref=e443] [cursor=pointer]
                      - button [ref=e445] [cursor=pointer]
                      - button [ref=e447] [cursor=pointer]
                - row [ref=e449]:
                  - gridcell [ref=e450]:
                    - generic [ref=e451]:
                      - button [ref=e452] [cursor=pointer]
                      - button [ref=e454] [cursor=pointer]
                      - button [ref=e456] [cursor=pointer]
                - row [ref=e458]:
                  - gridcell [ref=e459]:
                    - generic [ref=e460]:
                      - button [ref=e461] [cursor=pointer]
                      - button [ref=e463] [cursor=pointer]
                      - button [ref=e465] [cursor=pointer]
                - row [ref=e467]:
                  - gridcell [ref=e468]:
                    - generic [ref=e469]:
                      - button [ref=e470] [cursor=pointer]
                      - button [ref=e472] [cursor=pointer]
                      - button [ref=e474] [cursor=pointer]
                - row [ref=e476]:
                  - gridcell [ref=e477]:
                    - generic [ref=e478]:
                      - button [ref=e479] [cursor=pointer]
                      - button [ref=e481] [cursor=pointer]
                      - button [ref=e483] [cursor=pointer]
                - row [ref=e485]:
                  - gridcell [ref=e486]:
                    - generic [ref=e487]:
                      - button [ref=e488] [cursor=pointer]
                      - button [ref=e490] [cursor=pointer]
                      - button [ref=e492] [cursor=pointer]
                - row [ref=e494]:
                  - gridcell [ref=e495]:
                    - generic [ref=e496]:
                      - button [ref=e497] [cursor=pointer]
                      - button [ref=e499] [cursor=pointer]
                      - button [ref=e501] [cursor=pointer]
                - row [ref=e503]:
                  - gridcell [ref=e504]:
                    - generic [ref=e505]:
                      - button [ref=e506] [cursor=pointer]
                      - button [ref=e508] [cursor=pointer]
                      - button [ref=e510] [cursor=pointer]
                - row [ref=e512]:
                  - gridcell [ref=e513]:
                    - generic [ref=e514]:
                      - button [ref=e515] [cursor=pointer]
                      - button [ref=e517] [cursor=pointer]
                      - button [ref=e519] [cursor=pointer]
              - rowgroup
            - generic [ref=e527]:
              - generic [ref=e528]: Showing 1 to 20 of 699 records
              - generic [ref=e529]: Page 1 of 35
              - button [ref=e532] [cursor=pointer]: "Page size: 20"
              - generic [ref=e534]:
                - button [disabled] [ref=e535]: Previous
                - button [ref=e537] [cursor=pointer]: Next
  - contentinfo [ref=e539]: © 2026 First Due
  - button [ref=e540] [cursor=pointer]
  - dialog "Add Training Category" [ref=e542]:
    - generic [ref=e544]:
      - generic [ref=e546]:
        - heading "Add Training Category" [level=2] [ref=e550]
        - button "Close" [ref=e551] [cursor=pointer]
      - generic [ref=e556]:
        - generic [ref=e559]:
          - generic [ref=e560]:
            - generic "Name" [ref=e561]
            - generic [ref=e562]: "*"
          - textbox "Name" [ref=e566]:
            - /placeholder: Category name
            - text: Unbranded Computers
        - generic [ref=e569]:
          - generic "Associated Topics" [ref=e571]
          - generic "Open dropdown" [ref=e573]:
            - button "Select topics" [ref=e577]:
              - generic [ref=e578]: Select topics
        - generic [ref=e582]:
          - generic "Linked Courses" [ref=e584]
          - generic "Open dropdown" [ref=e586]
        - generic [ref=e591]:
          - generic [ref=e592]:
            - generic [ref=e593]: Associated Courses
            - button "Show tooltip" [ref=e595]
          - generic "Open dropdown" [ref=e598]:
            - button "Select courses" [ref=e602]:
              - generic [ref=e603]: Select courses
      - generic [ref=e606]:
        - button "Cancel" [ref=e607] [cursor=pointer]
        - button "Create" [ref=e608] [cursor=pointer]: Create
```

# Test source

```ts
  1   | import type { Actor } from '../Actor';
  2   | import { Interaction } from '../Interaction';
  3   | import type { Target } from '../Target';
  4   | import { resolveLocator } from '../Target';
  5   | import { BrowseTheWeb } from '../abilities/BrowseTheWeb';
  6   | import { Timeouts } from '@/config';
  7   | 
  8   | type SelectorState = 'attached' | 'detached' | 'visible' | 'hidden';
  9   | 
  10  | type WaitCondition =
  11  |   | { type: 'selector'; target: Target | string; state?: SelectorState; timeout?: number }
  12  |   | { type: 'load'; state?: 'load' | 'domcontentloaded' | 'networkidle' }
  13  |   | { type: 'url'; pathFragment: string; negate?: boolean; timeout?: number }
  14  |   | { type: 'urlOrError'; pathFragment: string; errorTarget: Target | string; timeout?: number };
  15  | 
  16  | export class Wait extends Interaction {
  17  |   private constructor(private readonly condition: WaitCondition) {
  18  |     super();
  19  |   }
  20  | 
  21  |   static until(
  22  |     target: Target | string,
  23  |     state: SelectorState = 'visible',
  24  |     timeout?: number,
  25  |   ): Wait {
  26  |     return new Wait({ type: 'selector', target, state, timeout });
  27  |   }
  28  | 
  29  |   static forLoadState(state: 'load' | 'domcontentloaded' | 'networkidle' = 'networkidle'): Wait {
  30  |     return new Wait({ type: 'load', state });
  31  |   }
  32  | 
  33  |   static untilUrlLeaves(pathFragment: string, timeout?: number): Wait {
  34  |     return new Wait({ type: 'url', pathFragment, negate: true, timeout });
  35  |   }
  36  | 
  37  |   static untilUrlLeavesOrError(
  38  |     pathFragment: string,
  39  |     errorTarget: Target | string,
  40  |     timeout?: number,
  41  |   ): Wait {
  42  |     return new Wait({ type: 'urlOrError', pathFragment, errorTarget, timeout });
  43  |   }
  44  | 
  45  |   describeAction(): string {
  46  |     switch (this.condition.type) {
  47  |       case 'selector': {
  48  |         const state = this.condition.state ?? 'visible';
  49  |         const timeoutSuffix = this.condition.timeout ? ` within ${this.condition.timeout}ms` : '';
  50  |         return `Wait until ${Interaction.targetLabel(this.condition.target)} is ${state}${timeoutSuffix}`;
  51  |       }
  52  |       case 'load':
  53  |         return `Wait for load state "${this.condition.state ?? 'networkidle'}"`;
  54  |       case 'url': {
  55  |         const timeoutSuffix = this.condition.timeout ? ` within ${this.condition.timeout}ms` : '';
  56  |         return this.condition.negate
  57  |           ? `Wait until URL leaves "${this.condition.pathFragment}"${timeoutSuffix}`
  58  |           : `Wait until URL contains "${this.condition.pathFragment}"${timeoutSuffix}`;
  59  |       }
  60  |       case 'urlOrError': {
  61  |         const timeoutSuffix = this.condition.timeout ? ` within ${this.condition.timeout}ms` : '';
  62  |         return `Wait until URL leaves "${this.condition.pathFragment}" or login error appears${timeoutSuffix}`;
  63  |       }
  64  |     }
  65  |   }
  66  | 
  67  |   describeDebugDetails(): string | undefined {
  68  |     switch (this.condition.type) {
  69  |       case 'selector':
  70  |         return Interaction.locatorDetail(this.condition.target);
  71  |       case 'urlOrError':
  72  |         return Interaction.locatorDetail(this.condition.errorTarget);
  73  |       default:
  74  |         return undefined;
  75  |     }
  76  |   }
  77  | 
  78  |   async performAs(actor: Actor): Promise<void> {
  79  |     const { page } = actor.abilityTo(BrowseTheWeb);
  80  | 
  81  |     switch (this.condition.type) {
  82  |       case 'selector':
> 83  |         await page.locator(resolveLocator(this.condition.target)).waitFor({
      |                                                                   ^ TimeoutError: locator.waitFor: Timeout 60000ms exceeded.
  84  |           state: this.condition.state,
  85  |           timeout: this.condition.timeout ?? Timeouts.default,
  86  |         });
  87  |         break;
  88  |       case 'load':
  89  |         await page.waitForLoadState(this.condition.state);
  90  |         break;
  91  |       case 'url': {
  92  |         const { pathFragment, negate, timeout } = this.condition;
  93  |         await page.waitForURL(
  94  |           (url) => negate
  95  |             ? !url.pathname.includes(pathFragment)
  96  |             : url.pathname.includes(pathFragment),
  97  |           {
  98  |             timeout: timeout ?? Timeouts.default,
  99  |             waitUntil: 'commit',
  100 |           },
  101 |         );
  102 |         break;
  103 |       }
  104 |       case 'urlOrError': {
  105 |         const { pathFragment, errorTarget, timeout } = this.condition;
  106 |         const resolvedTimeout = timeout ?? Timeouts.default;
  107 |         const errorLocator = page
  108 |           .locator(resolveLocator(errorTarget))
  109 |           .filter({ hasText: /\S/ });
  110 | 
  111 |         await Promise.race([
  112 |           page.waitForURL(
  113 |             (url) => !url.pathname.includes(pathFragment),
  114 |             { timeout: resolvedTimeout, waitUntil: 'commit' },
  115 |           ),
  116 |           errorLocator.first().waitFor({ state: 'visible', timeout: resolvedTimeout }).then(async () => {
  117 |             const message = (await errorLocator.first().textContent())?.trim() ?? 'Unknown login error';
  118 |             throw new Error(`Login failed: ${message}`);
  119 |           }),
  120 |         ]);
  121 |         break;
  122 |       }
  123 |     }
  124 |   }
  125 | }
  126 | 
```