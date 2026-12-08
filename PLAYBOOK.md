# 02 — Vernacular Edition Layer (Hindi / Marathi / Tamil / Malayalam / Gujarati)

| | |
|---|---|
| **Market** | India |
| **Tier** | **Not a product — a layer.** Applied to any validated title |
| **Portfolio score** | **68 / 100** (rank 7 of 13) as a standalone product; far higher as a multiplier |
| **Reader** | Tier-2/3 practical readers who think in a regional language |
| **Price** | ₹99–₹199 per edition |
| **Incremental effort** | ~30% of the original title **[A]** |
| **Status** | Phase 4 — applied to whichever title has the best sell-through |

> Evidence tags: **[S]** sourced · **[D]** directional · **[A]** our assumption. See the [playbook legend](https://github.com/techdeveloper-org/AI-Ebooks-India/blob/main/README.md#2-evidence-legend-read-this-before-trusting-any-number).

---

## 1. Problem statement

### 1.1 The gap is real and it is large

The source research is right about the demand and right about the supply shortfall:

| Signal | Value | Tag |
|---|---|:--:|
| Pratilipi user base skew | ~70% women, heavily Tier-2/3 | **[S]** |
| Malayalam share of Pratilipi monthly actives | ~25% | **[S]** |
| Composition of vernacular digital reading supply | ~70% fiction | **[S]** |
| Regional-language e-book demand trend | Surging on smartphone penetration (Statista) | **[S]** |
| Indian languages KDP supports for publishing | 5 — Hindi, Tamil, Malayalam, Marathi, Gujarati (Word docs only) | **[S]** |
| Royalty on vernacular titles | Same 70% band | **[S]** |

Millions of people read comfortably in Hindi, Marathi, Tamil, Malayalam and Gujarati. What they are offered is romance and exam prep. **Practical non-fiction — finance, government schemes, digital and AI skills, small-business operations — is structurally under-produced**, and it is the exact category this portfolio produces.

### 1.2 So why is this not product #1?

Because "publish practical non-fiction in Hindi" is not a product decision — it is a **distribution decision applied to a product that already works**.

Launching directly into a vernacular market stacks three unproven things on top of each other:

| Unknown | Why it is dangerous first |
|---|---|
| **Is the topic right?** | You cannot read reviews and refine if the book is your first ever |
| **Is the translation good?** | You have no baseline to compare against, and you probably cannot judge it yourself |
| **Does the channel work?** | Vernacular readers are the hardest audience in the portfolio to reach online — no LinkedIn, no Twitter, mostly YouTube and WhatsApp |

Sequenced *after* an English title has sold and been reviewed, all three collapse into one: **can we translate well?** That is a solvable problem with a known cost.

> **The rule:** never let a vernacular edition be the first test of a topic. It should be the *reward* for a topic that already passed.

---

## 2. Why this is still unsolved

| Barrier | Detail |
|---|---|
| **Machine translation is not the hard part any more — idiom is** | Modern models produce grammatically correct Hindi. They also produce Hindi that reads like it was translated, uses register inconsistently, and keeps American examples ("a 401(k)", "$50,000 salary") that are meaningless to the reader |
| **Nobody wants to pay for native review** | It costs ₹3,000–8,000 per title **[A]** and produces no visible artefact. It is the first line cut from every budget — and cutting it is what makes vernacular publishing fail |
| **KDP's vernacular pipeline is awkward** | Only 5 languages, Word documents only, and category/keyword surfaces that behave differently from English **[S]** |
| **Price ceiling is genuinely lower** | ₹99–199 versus ₹249–349. The unit economics only work as an *incremental* edition, never as a from-scratch project |
| **Discovery is a different game** | Vernacular readers are not on the channels most self-publishers use. YouTube in the target language is close to the only reliable path |

**The consequence:** most attempts ship a raw machine translation, read badly, get 2-star reviews, and conclude "vernacular does not sell". The market did not reject the language — it rejected the quality.

---

## 3. Which titles get a vernacular edition, and in which language

| Title | Hindi | Marathi | Tamil | Gujarati | Rationale |
|---|:--:|:--:|:--:|:--:|---|
| [01 — Scheme guides](01-government-scheme-citizen-guides.md) | **Yes** | Yes | Yes | Yes | The reader is *definitionally* vernacular. Arguably Hindi should be the primary, not the translation |
| [04 — Freelancer GST/ITR](04-freelancer-gst-itr-guides.md) | Yes | Maybe | Maybe | — | Indian freelancers skew English-comfortable; lower priority |
| [03 — AI for professions](03-ai-playbooks-indian-professions.md) | **Yes** | Yes | Yes | — | Teachers and shopkeepers in Tier-2/3 are the strongest sub-segments |
| [05 — NPS / personal finance](05-vernacular-personal-finance-nps.md) | **Yes** | Yes | Yes | Yes | Vernacular is the entire point of this title |
| 07, 08, 09, 11 (global) | — | — | — | — | Wrong market entirely |

**Language priority order: Hindi → Marathi → Tamil → Gujarati → Malayalam.** Hindi first for reach; Marathi and Gujarati next because Tier-2/3 business density is high and competition is thinner than Tamil.

---

## 4. The AI solution

### 4.1 Core principle

> **AI translates. A native speaker decides whether it is publishable. There is no version of this layer where the second step is optional.**

### 4.2 Pipeline

```mermaid
flowchart TD
    A["<b>1 · Source title</b><br/>English edition that has<br/>already sold and been reviewed"] --> B
    B["<b>2 · Terminology lock</b><br/>Fix the glossary first:<br/>which terms stay English,<br/>which get translated"] --> C
    C["<b>3 · Section translation</b><br/>Chapter by chapter, with the<br/>glossary and a register spec"] --> D
    D["<b>4 · Localisation pass</b><br/>Examples · names · amounts ·<br/>tools · cultural references"] --> E
    E["<b>5 · NATIVE REVIEW</b><br/><b>HUMAN GATE.</b><br/>Does this read as if written,<br/>not translated?"] --> F
    F["<b>6 · Fact re-check</b><br/>Numbers survive translation intact;<br/>digits and units re-verified"] --> G
    G["<b>7 · Format + publish</b><br/>DOCX for KDP · vernacular keywords ·<br/>vernacular categories"]

    E -.->|"reads as translated"| C
```

### 4.3 The terminology lock — the step everyone skips

Decide *before* translating which terms stay in English. Getting this wrong is the most visible failure mode, in both directions.

| Category | Decision | Example |
|---|---|---|
| Statutory and form names | **Keep English** | "ITR-4", "GSTR-3B", "Udyam", "CGTMSE" — translating these makes the book unusable at the counter |
| Product and tool names | **Keep English** | "ChatGPT", "Google Sheets", "WhatsApp Business" |
| Everyday process verbs | **Translate** | apply, upload, verify, reject |
| Financial concepts | **Translate, with the English in brackets on first use** | ब्याज दर (interest rate) |
| Numbers, dates, amounts | **Never touch** | Digits pass through the pipeline unmodified and are re-verified afterwards |

**Register specification:** write it down once and reuse it for every title. For this portfolio: *respectful but not formal, second person, short sentences, no Sanskritised officialese.* The reader has already rejected officialese — that is why they bought the book.

### 4.4 What the native reviewer is actually asked

Not "is this correct?" — a machine translation is usually correct. Four questions:

1. Would a person who writes this language **write it this way**, or is this obviously translated?
2. Is the **register consistent** — does it drift between formal and casual across chapters?
3. Are the **examples localised**, or is there still a Chicago consultant billing in dollars?
4. Would you **give this to a family member** without apologising for it first?

A "no" to question 4 sends the chapter back. This gate is the entire value of the layer.

---

## 5. Economics

| Line | Cost per language edition | Note |
|---|---:|---|
| Translation (API) | ₹300–1,200 | The cheapest line, and the least important |
| Localisation pass (API + founder) | ₹200–800 | |
| **Native-speaker review** | **₹3,000–8,000** | **The line that decides whether this works** |
| Fact re-check | ₹200–600 | Digits and units |
| Formatting to KDP DOCX | ₹500–2,000 | KDP vernacular accepts Word only **[S]** |
| Vernacular cover variant | ₹500–1,500 | |
| **Total** | **₹4,700–14,100** | **[A]** ≈ 30% of an original title |

**Break-even at ₹9,000 [A] and ₹149 list (~₹100/sale): ~90 copies per language edition.**

**The economic case in one line:** a Hindi edition of a title that already sells 300 English copies is the cheapest incremental revenue in the portfolio. A Hindi edition of a title that has never sold anything is a second gamble on a losing bet.

---

## 6. Benefits

### To the reader
- Reads the material in the language they think in, which for practical instruction is not a preference but a comprehension difference.
- Gets practical non-fiction in a market that offers them mostly fiction and exam prep.

### To the business
| Benefit | Detail |
|---|---|
| **Cheapest incremental revenue** | ~30% of the cost for a new SKU, new keyword surface and new category ranking |
| **Uncontested Amazon SEO** | Hindi and Marathi keyword slots are far less contested than English |
| **Same 70% royalty** | KDP does not penalise vernacular **[S]** |
| **Multiplier, not an addition** | Four titles × three languages is twelve SKUs off four bodies of research |
| **Structural gap** | ~70% of vernacular digital supply is fiction **[S]** — practical non-fiction has almost no competition |

---

## 7. Risks and mitigations

| Risk | Severity | Mitigation |
|---|:--:|---|
| **Raw MT shipped without native review** | **Critical** | Hard gate. No exceptions, ever. A bad Hindi edition poisons every future Hindi title under the same author name |
| A number corrupts in translation | High | Digits pass through untouched; a fact re-check runs after translation, not before |
| Register drift across chapters | Medium | One written register spec, reused; reviewer checks consistency explicitly |
| Statutory term translated and made unusable | Medium | Terminology lock before translation begins |
| Vernacular reader cannot be reached | Medium | YouTube in the target language before launch, not after |
| KDP format friction (DOCX only) | Low | Formatting adapter built once, reused for all five languages |

---

## 8. Validation plan

1. Translate **one chapter** of the best-selling English title. Give it to two native speakers cold. Ask only question 4 from §4.4: *would you give this to a family member?*
2. If both say yes → translate the full title. If either hesitates → the pipeline is not ready and no amount of volume will fix it.
3. Publish one Hindi edition. Measure for 90 days before committing to a second language.

### Gates
| Gate | Threshold | If missed |
|---|---|---|
| Chapter test | 2/2 native readers pass question 4 | Rework the register spec and glossary; retest before spending on a full title |
| First Hindi edition | 60+ copies in 90 days | Under 20 → the channel is the problem, not the language. Fix YouTube before the next edition |
| Second language | Only after Hindi clears its gate | Never run two languages in parallel on an unvalidated pipeline |

### Kill criteria
- Any vernacular edition drops below 3.5★ on translation-quality complaints → **stop the layer entirely**, fix the review gate, re-issue. Language reputation is shared across every title you will ever publish in it.

---

## 9. Build plan (per language edition, ~3 weeks)

| Week | Deliverable |
|:--:|---|
| 1 | Terminology lock + register spec; one chapter translated and cold-tested |
| 2 | Full translation + localisation pass; native review; rework |
| 3 | Fact re-check, DOCX formatting, vernacular keywords and categories, cover variant, publish |

---

## 10. Reuse from the Knowledge Production Core

| Module | Status |
|---|---|
| **Vernacular layer** | **Built here** — reused by every India title |
| Fact-check layer | Reused from [04](04-freelancer-gst-itr-guides.md), re-run post-translation |
| Publishing adapter | Extended here for KDP DOCX and vernacular metadata |
| Asset generator | Extended for vernacular covers and sales copy |

---

*Related: [Playbook README](https://github.com/techdeveloper-org/AI-Ebooks-India/blob/main/README.md) · [01 — Scheme Guides](01-government-scheme-citizen-guides.md) · [05 — NPS / Personal Finance](05-vernacular-personal-finance-nps.md)*
