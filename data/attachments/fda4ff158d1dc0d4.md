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
                  - gridcell [ref=e239]: AutoCat-1788514314138
                  - gridcell [ref=e240]: 09/04/2026
                  - gridcell [ref=e241]: Mark Bark
                  - gridcell [ref=e242]
                  - gridcell [ref=e243]: C
                - row [ref=e244]:
                  - gridcell [ref=e245]: AutoCat-1788514449796
                  - gridcell [ref=e246]: 09/04/2026
                  - gridcell [ref=e247]: Mark Bark
                  - gridcell [ref=e248]: TOP
                  - gridcell [ref=e249]: ALL
                - row [ref=e250]:
                  - gridcell [ref=e251]: AutoCat-1788587265808
                  - gridcell [ref=e252]: 09/05/2026
                  - gridcell [ref=e253]: Mark Bark
                  - gridcell [ref=e254]
                  - gridcell [ref=e255]
                - row [ref=e256]:
                  - gridcell [ref=e257]: AutoCat-1788587275816
                  - gridcell [ref=e258]: 09/05/2026
                  - gridcell [ref=e259]: Mark Bark
                  - gridcell [ref=e260]
                  - gridcell [ref=e261]
                - row [ref=e262]:
                  - gridcell [ref=e263]: AutoCat-1788674128507
                  - gridcell [ref=e264]: 09/06/2026
                  - gridcell [ref=e265]: Mark Bark
                  - gridcell [ref=e266]
                  - gridcell [ref=e267]
                - row [ref=e268]:
                  - gridcell [ref=e269]: AutoCat-1788674138858
                  - gridcell [ref=e270]: 09/06/2026
                  - gridcell [ref=e271]: Mark Bark
                  - gridcell [ref=e272]
                  - gridcell [ref=e273]
                - row [ref=e274]:
                  - gridcell [ref=e275]: AutoCat-1788760906980
                  - gridcell [ref=e276]: 09/07/2026
                  - gridcell [ref=e277]: Mark Bark
                  - gridcell [ref=e278]
                  - gridcell [ref=e279]
                - row [ref=e280]:
                  - gridcell [ref=e281]: AutoCat-1788760931336
                  - gridcell [ref=e282]: 09/07/2026
                  - gridcell [ref=e283]: Mark Bark
                  - gridcell [ref=e284]
                  - gridcell [ref=e285]
                - row [ref=e286]:
                  - gridcell [ref=e287]: AutoCat-1788792733626
                  - gridcell [ref=e288]: 09/07/2026
                  - gridcell [ref=e289]: Mark Bark
                  - gridcell [ref=e290]
                  - gridcell [ref=e291]
                - row [ref=e292]:
                  - gridcell [ref=e293]: AutoCat-1788792739650
                  - gridcell [ref=e294]: 09/07/2026
                  - gridcell [ref=e295]: Mark Bark
                  - gridcell [ref=e296]
                  - gridcell [ref=e297]
                - row [ref=e298]:
                  - gridcell [ref=e299]: AutoCat-1788846164382
                  - gridcell [ref=e300]: 09/08/2026
                  - gridcell [ref=e301]: Mark Bark
                  - gridcell [ref=e302]
                  - gridcell [ref=e303]
                - row [ref=e304]:
                  - gridcell [ref=e305]: AutoCat-1788846177826
                  - gridcell [ref=e306]: 09/08/2026
                  - gridcell [ref=e307]: Mark Bark
                  - gridcell [ref=e308]
                  - gridcell [ref=e309]
                - row [ref=e310]:
                  - gridcell [ref=e311]: AutoCat-1788932459196
                  - gridcell [ref=e312]: 09/09/2026
                  - gridcell [ref=e313]: Mark Bark
                  - gridcell [ref=e314]
                  - gridcell [ref=e315]
                - row [ref=e316]:
                  - gridcell [ref=e317]: AutoCat-1788932469255
                  - gridcell [ref=e318]: 09/09/2026
                  - gridcell [ref=e319]: Mark Bark
                  - gridcell [ref=e320]
                  - gridcell [ref=e321]
                - row [ref=e322]:
                  - gridcell [ref=e323]: AutoCat-1789019017402
                  - gridcell [ref=e324]: 09/10/2026
                  - gridcell [ref=e325]: Mark Bark
                  - gridcell [ref=e326]
                  - gridcell [ref=e327]
                - row [ref=e328]:
                  - gridcell [ref=e329]: AutoCat-1789019028040
                  - gridcell [ref=e330]: 09/10/2026
                  - gridcell [ref=e331]: Mark Bark
                  - gridcell [ref=e332]
                  - gridcell [ref=e333]
                - row [ref=e334]:
                  - gridcell [ref=e335]: AutoCat-1789105649135
                  - gridcell [ref=e336]: 09/11/2026
                  - gridcell [ref=e337]: Mark Bark
                  - gridcell [ref=e338]
                  - gridcell [ref=e339]
              - rowgroup [ref=e340]:
                - row [ref=e341]:
                  - gridcell [ref=e342]:
                    - generic [ref=e343]:
                      - button [ref=e344] [cursor=pointer]
                      - button [ref=e346] [cursor=pointer]
                - row [ref=e348]:
                  - gridcell [ref=e349]:
                    - generic [ref=e350]:
                      - button [ref=e351] [cursor=pointer]
                      - button [ref=e353] [cursor=pointer]
                - row [ref=e355]:
                  - gridcell [ref=e356]:
                    - generic [ref=e357]:
                      - button [ref=e358] [cursor=pointer]
                      - button [ref=e360] [cursor=pointer]
                - row [ref=e362]:
                  - gridcell [ref=e363]:
                    - generic [ref=e364]:
                      - button [ref=e365] [cursor=pointer]
                      - button [ref=e367] [cursor=pointer]
                - row [ref=e369]:
                  - gridcell [ref=e370]:
                    - generic [ref=e371]:
                      - button [ref=e372] [cursor=pointer]
                      - button [ref=e374] [cursor=pointer]
                - row [ref=e376]:
                  - gridcell [ref=e377]:
                    - generic [ref=e378]:
                      - button [ref=e379] [cursor=pointer]
                      - button [ref=e381] [cursor=pointer]
                - row [ref=e383]:
                  - gridcell [ref=e384]:
                    - generic [ref=e385]:
                      - button [ref=e386] [cursor=pointer]
                      - button [ref=e388] [cursor=pointer]
                - row [ref=e390]:
                  - gridcell [ref=e391]:
                    - generic [ref=e392]:
                      - button [ref=e393] [cursor=pointer]
                      - button [ref=e395] [cursor=pointer]
                - row [ref=e397]:
                  - gridcell [ref=e398]:
                    - generic [ref=e399]:
                      - button [ref=e400] [cursor=pointer]
                      - button [ref=e402] [cursor=pointer]
                - row [ref=e404]:
                  - gridcell [ref=e405]:
                    - generic [ref=e406]:
                      - button [ref=e407] [cursor=pointer]
                      - button [ref=e409] [cursor=pointer]
                - row [ref=e411]:
                  - gridcell [ref=e412]:
                    - generic [ref=e413]:
                      - button [ref=e414] [cursor=pointer]
                      - button [ref=e416] [cursor=pointer]
                - row [ref=e418]:
                  - gridcell [ref=e419]:
                    - generic [ref=e420]:
                      - button [ref=e421] [cursor=pointer]
                      - button [ref=e423] [cursor=pointer]
                - row [ref=e425]:
                  - gridcell [ref=e426]:
                    - generic [ref=e427]:
                      - button [ref=e428] [cursor=pointer]
                      - button [ref=e430] [cursor=pointer]
                - row [ref=e432]:
                  - gridcell [ref=e433]:
                    - generic [ref=e434]:
                      - button [ref=e435] [cursor=pointer]
                      - button [ref=e437] [cursor=pointer]
                - row [ref=e439]:
                  - gridcell [ref=e440]:
                    - generic [ref=e441]:
                      - button [ref=e442] [cursor=pointer]
                      - button [ref=e444] [cursor=pointer]
                - row [ref=e446]:
                  - gridcell [ref=e447]:
                    - generic [ref=e448]:
                      - button [ref=e449] [cursor=pointer]
                      - button [ref=e451] [cursor=pointer]
                - row [ref=e453]:
                  - gridcell [ref=e454]:
                    - generic [ref=e455]:
                      - button [ref=e456] [cursor=pointer]
                      - button [ref=e458] [cursor=pointer]
                - row [ref=e460]:
                  - gridcell [ref=e461]:
                    - generic [ref=e462]:
                      - button [ref=e463] [cursor=pointer]
                      - button [ref=e465] [cursor=pointer]
                - row [ref=e467]:
                  - gridcell [ref=e468]:
                    - generic [ref=e469]:
                      - button [ref=e470] [cursor=pointer]
                      - button [ref=e472] [cursor=pointer]
                - row [ref=e474]:
                  - gridcell [ref=e475]:
                    - generic [ref=e476]:
                      - button [ref=e477] [cursor=pointer]
                      - button [ref=e479] [cursor=pointer]
              - rowgroup
            - generic [ref=e487]:
              - generic [ref=e488]: Showing 1 to 20 of 595 records
              - generic [ref=e489]: Page 1 of 30
              - button [ref=e492] [cursor=pointer]: "Page size: 20"
              - generic [ref=e494]:
                - button [disabled] [ref=e495]: Previous
                - button [ref=e497] [cursor=pointer]: Next
  - contentinfo [ref=e499]: © 2026 First Due
  - dialog "Add Training Category" [ref=e501]:
    - generic [ref=e503]:
      - generic [ref=e505]:
        - heading "Add Training Category" [level=2] [ref=e509]
        - button "Close" [ref=e510] [cursor=pointer]
      - generic [ref=e515]:
        - generic [ref=e518]:
          - generic [ref=e519]:
            - generic "Name" [ref=e520]
            - generic [ref=e521]: "*"
          - textbox "Name" [ref=e525]:
            - /placeholder: Category name
            - text: Soft Tools
        - generic [ref=e528]:
          - generic "Associated Topics" [ref=e530]
          - generic "Open dropdown" [ref=e532]:
            - button "Select topics" [ref=e536]:
              - generic [ref=e537]: Select topics
        - generic [ref=e541]:
          - generic "Linked Courses" [ref=e543]
          - generic "Open dropdown" [ref=e545]
        - generic [ref=e550]:
          - generic [ref=e551]:
            - generic [ref=e552]: Associated Courses
            - button "Show tooltip" [ref=e554]
          - generic "Open dropdown" [ref=e557]:
            - button "Select courses" [ref=e561]:
              - generic [ref=e562]: Select courses
      - generic [ref=e565]:
        - button "Cancel" [ref=e566] [cursor=pointer]
        - button "Create" [ref=e567] [cursor=pointer]: Create
  - button "Chat" [ref=e569] [cursor=pointer]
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