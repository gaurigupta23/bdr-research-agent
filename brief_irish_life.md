# Irish Life: BDR brief (19 Dec 2026)

## 1. What it does and what it has announced recently
- **Business:** Irish Life was established in 1939 and is Ireland's leading life and pensions company. It provides life and health insurance, pensions and investments to individuals, plus risk, pension, health and wellbeing solutions for employers. It has been part of Great-West Lifeco since 2013 ([Wikipedia](https://en.wikipedia.org/wiki/Irish_Life)).
- **HQ and community pledge (23 Jun 2026):** It opened its redeveloped Dublin HQ and committed 1% of annual pre-tax earnings to community, environmental and societal initiatives ([Business Plus](https://businessplus.ie/news/irish-life-opens-redeveloped-dublin-hq/)). The building will house up to 3,000 staff from Irish Life and other Great-West businesses across Europe ([Dublin People](https://dublinpeople.com/news/northsidewest/articles/2026/07/02/irish-life-pledges-long-term-investment-in-d1/)).
- **Health pricing (27 Feb 2026):** Irish Life Health raised premiums by an average of 5.9% from 1 April. ([Irish Examiner](https://www.irishexaminer.com/news/arid-41801240.html)).
- **Parent results (4 Nov 2026):** Great-West's Q3 2026 results showed record base earnings and a record base return on equity ([Kalkine](https://kalkine.ca/news/dividend-stocks/can-great-west-lifeco-tsxgwo-keep-delivering-dividend-growth-as-empower-drives-record-earnings)). Irish Life-specific Q3 figures: not found.
- **AI hiring (Nov–Dec 2026):** Irish Life is recruiting for an AI Acceleration Hub in Dublin City Centre ([job post, 3 Dec 2026](https://freehire.me/jobs/ai-devops-engineering-lead-hybrid-dublin-irish-life-group-rnf3o5sy)).

## 2. AI it already uses
- **CARA (in-house claims assistant):** It won a 2024 AI Award for claims processing ([AI Awards](https://aiawards.ie/sixth-annual-ai-awards-celebrates-irish-ai-innovation-in-2024/)). It uses document recognition to analyse member data ([Great-West 2024 report](https://www.greatwestlifeco.com/content/dam/gwlco/documents/reports/2025/lifeco-2024-annual-report.pdf)). The Q4 2025 call described continued development of CARA ([transcript](https://www.investing.com/news/transcripts/earnings-call-transcript-greatwest-lifeco-q4-2025-earnings-beat-forecasts-93CH-4503526)). The underlying model vendor: not found.
- **Ushur (vendor):** Ushur auto-triages nearly all of Irish Life's incoming customer emails, and its Intelligent Document Automation product handles pension contribution files ([Ushur case study](https://ushur.ai/resources/irish-life-data-intake), vendor-authored).
- **Kreoh (vendor):** A governed "Tailored AI Harness" was developed by Irish Life's European Technology Team with Kreoh for regulated workflows. The pair won silver for Best New AI & ML Project at the 2026 National Digital Awards. The €25.9m capacity figure is Kreoh's own estimate ([Kreoh](https://www.kreoh.com/case-study/irish-life-case-study)).
- **Likely Microsoft Azure stack (inferred):** A Responsible AI Engineer listing names Azure AI Foundry, Azure OpenAI and RAG as skills ([listing, ~Nov 2026](https://typescriptjobs.net/jobs/responsible-ai-engineer-at-irish-life-canada-life-ireland-uk)). This comes from an aggregator, not Irish Life directly. LeadIQ also lists Google Cloud and ServiceNow in the tech stack ([LeadIQ](https://leadiq.com/c/irish-life/5a1d8b1f2400002400662316)).
- **Group direction:** Great-West says it is investing hundreds of millions of dollars in technology and data foundations to leverage AI ([annual meeting](https://www.greatwestlifeco.com/who-we-are/corporate-governance/annual-meeting.html)).
- **Anthropic or Claude use:** not found.

## 3. Three Claude use cases (all hypotheses)
1. **Hypothesis: AI Acceleration Hub engineering, with Claude Code.** *Problem:* the Hub is hiring AI DevOps and responsible-AI engineers to ship and run AI services in production. Its listings describe building, deploying and operating AI-enabled services alongside delivery squads ([source](https://freehire.me/jobs/ai-devops-engineering-lead-hybrid-dublin-irish-life-group-rnf3o5sy)). Claude Code could speed up CI/CD, test and evaluation work, and integration with legacy systems. CARA already integrates with legacy systems ([AI Awards](https://aiawards.ie/sixth-annual-ai-awards-celebrates-irish-ai-innovation-in-2024/)).
2. **Hypothesis: Claims and corporate pensions operations, with the Claude API.** *Problem:* unstructured documents and email still need extraction, triage and draft replies, currently using Ushur and CARA (see section 2). The API could add long-document reasoning with human review. Overlap with existing tools is the risk.
3. **Hypothesis: Compliance, risk and actuarial teams, with Claude Enterprise.** *Problem:* knowledge workers analyse policy and regulatory documents. The Kreoh harness already covers compliance checklists and RACI outputs (see section 2). Enterprise would serve broader, ad-hoc work outside that tool. I found no source on current staff-wide assistant use.

## 4. Roles to approach
- **Chief Information Officer.** A public source named Ashling Cunningham in this role: Business & Finance's CIO 100 Index 2024 ([source](https://businessandfinance.com/cio-100-index-2024-part-1/), 2024, roughly mid-year). TheOrg also says she has been at Irish Life since June 2023 ([TheOrg](https://theorg.com/org/irish-life-assurance-plc/org-chart/ashling-cunningham), undated). Check this is still current.
- **Chief Executive.** Declan Bolger was named as CEO in a 23 June 2026 article ([Business Plus](https://businessplus.ie/news/irish-life-opens-redeveloped-dublin-hq/)). He is probably too senior for a first contact.
- **Director of IT.** Ken Lynch is described as Director of IT on a vendor page ([Ushur](https://ushur.ai/resources/irish-life-delivering-customer-experiences-with-ushur), undated, indexed about Aug 2026).
- **Innovation and data lead.** Peter Fitzsimons was Senior Manager, Innovation and Data ([AI Ireland podcast, 9 Jan 2025](https://aiireland.ie/2025/01/09/e180-redefining-insurance-with-ai-with-irish-lifes-peter-fitzsimons/)). That is nearly two years old, so verify.
- **Titles to find (no names found):** Head of the AI Acceleration Hub; Senior Manager, Responsible AI; Chief Data Officer or equivalent; Head of Claims; Chief Compliance Officer.

## 5. Discovery questions
1. Which model providers do the AI Acceleration Hub and CARA run on today, and is that choice set at Irish Life or by Great-West?
2. How are Hub squads using AI coding assistants now, and what limits them?
3. What does a new model or vendor need to pass in your Responsible AI evaluation and guardrail process?
4. Where do claims or pension operations still depend on manual document handling after CARA and Ushur?
5. What are your data residency and EU AI Act requirements for health and pension data?

## 6. First email (about 95 words)
> Subject: AI Acceleration Hub: a question
>
> Hi [Name],
>
> I'm [Name] at Anthropic. I noticed Irish Life is hiring AI DevOps and Responsible AI engineers for the AI Acceleration Hub, and that CARA is still being developed.
>
> Claude Code and the Claude API may be relevant to building and testing AI services in a regulated setting. I don't know your current stack, so I may be wrong.
>
> Could I have 20 minutes with whoever leads the Hub to compare notes? If platform choices are settled, tell me and I'll stop.
>
> [Name]

## 7. Qualification
- **Strongest reason to pursue:** Irish Life is visibly building AI capacity. It has a dedicated Hub, and the Hub's engineering and responsible-AI roles were posted on 27 Nov and 3 Dec 2026. Its parent is also putting money into AI foundations, as noted in section 2.
- **Strongest reason not to:** It already has a governed in-house platform and vendors (CARA, Ushur, Kreoh). Job listings point to a Microsoft Azure stack, and the European technology function is shared with Canada Life. Vendor decisions may therefore sit with Great-West or Microsoft, and I found no sign of an existing Anthropic relationship or an open need.

**Gaps:** I found no Irish Life-specific Q3 results or AI budget. I found no current Hub head or CDO named in a public source. I excluded one site's claims about a consumer "AI Advisor" app because I couldn't corroborate them.

## Sources searched and cited
- https://theorg.com/org/irish-life-assurance-plc
- https://en.wikipedia.org/wiki/Irish_Life
- https://businessplus.ie/news/irish-life-opens-redeveloped-dublin-hq/
- https://dublinpeople.com/news/northsidewest/articles/2026/07/02/irish-life-pledges-long-term-investment-in-d1/
- https://www.irishexaminer.com/news/arid-41801240.html
- https://kalkine.ca/news/dividend-stocks/can-great-west-lifeco-tsxgwo-keep-delivering-dividend-growth-as-empower-drives-record-earnings
- https://freehire.me/jobs/ai-devops-engineering-lead-hybrid-dublin-irish-life-group-rnf3o5sy
- https://aiawards.ie/sixth-annual-ai-awards-celebrates-irish-ai-innovation-in-2024/
- https://www.greatwestlifeco.com/content/dam/gwlco/documents/reports/2025/lifeco-2024-annual-report.pdf
- https://www.investing.com/news/transcripts/earnings-call-transcript-greatwest-lifeco-q4-2025-earnings-beat-forecasts-93CH-4503526
- https://ushur.ai/resources/irish-life-data-intake
- https://www.kreoh.com/case-study/irish-life-case-study
- https://typescriptjobs.net/jobs/responsible-ai-engineer-at-irish-life-canada-life-ireland-uk
- https://leadiq.com/c/irish-life/5a1d8b1f2400002400662316
- https://www.greatwestlifeco.com/who-we-are/corporate-governance/annual-meeting.html
- https://businessandfinance.com/cio-100-index-2024-part-1/
- https://theorg.com/org/irish-life-assurance-plc/org-chart/ashling-cunningham
- https://ushur.ai/resources/irish-life-delivering-customer-experiences-with-ushur
- https://aiireland.ie/2025/01/09/e180-redefining-insurance-with-ai-with-irish-lifes-peter-fitzsimons/