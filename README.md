# Extended reality adoption assessment tool

A staged diagnostic pipeline that helps an industrial organisation decide whether and how to adopt
extended reality for one task. Three roles answer their own questionnaire, four layers of rules run
in parallel, and a report names what to look at and who should act on it. English and German.

Built for the research paper *From Pilot to Scale: A Diagnostic Artifact for Multi-Actor XR
Adoption in Industry*, by Kussai Al Jairoudi, Matheus Lenzi dos Santos, Faikar Zakky Haidar,
Andreas Straube and Fernanda Ramirez Rodriguez. Accepted at STE2027, Bangkok, 24-26 February 2027.

## What it looks like

The four configurations the gate can record. Which roles sit in which organisation decides what
Layer 4 asks, and which relationships have to be verified rather than taken on trust.

![The four configurations: A in-house, B1 supplier builds and sets up, B2 supplier builds and the adopting company sets up, C fully distributed](documentation/images/configuration-gate.png)

The company page. One row per deployment, one link per role, and the report when the answers are in.

![The company page, listing three deployments with Adopter, Developer and Integrator links and a report link each](documentation/images/company-page.png)

The adopter questionnaire. Each role is asked only what it can answer for itself.

![The adopter form, with the task context at the top and the Danger, Immersion, Verification, Expertise, Collaboration, Site conditions and concerns sections below](documentation/images/form-adopter.png)

The report. A plain summary, the fit score against what the equipment delivers, then the findings
per layer, each with the role that should act on it.

![The report, with the summary, the task and technology fit score, and the findings grouped by layer](documentation/images/report-full.png)

The screenshots come from a test deployment with invented answers, not from a real company.

## Documentation

| | |
| --- | --- |
| [The model](documentation/model.md) | The three roles, the four layers, the configuration gate, the fit score |
| [Questions](documentation/questions.md) | All 87 questions, as the forms ask them |
| [Rules](documentation/rules.md) | All 53 rules, their inputs and what the report shows |
| [Architecture](documentation/architecture.md) | How the code becomes n8n workflows, and how it is tested |
| [Counts](documentation/counts.md) | Items and rules per layer and role, and why 85 are asked of 87 defined |
| [Thresholds](documentation/thresholds.md) | The cutoffs the scale rules use, and why they are set there |
| [Traceability](documentation/traceability.md) | Every item, the source it comes from, and the rules that read it |

The paper's supplementary material is the evaluation behind the developer pre-fill: the scores in
[`data/`](data/) and the thesis they are extracted from.

## Running it

Needs Node.js 20 or newer and an [n8n](https://n8n.io) instance, version 2.2.5 or compatible.

```bash
npm test                       # runs without n8n and without the evaluation data
```

To build and deploy, copy each example file and fill it in:

```bash
cp .env.example .env                                                   # an n8n API key
cp configuration/instance.example.json configuration/instance.json     # the n8n host URL
cp configuration/tables.example.json configuration/tables.json         # five Data Table IDs
cp configuration/credentials.example.json configuration/credentials.json
cp data/devices.example.csv data/devices.csv
cp data/platforms.example.csv data/platforms.csv
npm run build                  # writes workflows/
npm run deploy                 # creates or updates them in n8n
```

In n8n, create three credentials and five Data Tables first, then put their IDs in
`configuration/`. `npm run deploy` refuses to run while an ID is missing.

| Credential | Used for |
| --- | --- |
| HTTP Basic Auth | the team page |
| OpenRouter | the report summary, fallback models |
| Google Gemini | the report summary, first models |

| Data Table | Columns |
| --- | --- |
| organisations | organisationSlug, organisationName, accessKey, createdAt |
| deployments | deploymentId, organisationSlug, organisationName, taskName, taskDescription, technology, rollout, createdAt |
| submissions | deploymentId, formName, respondentName, submissionAnswers, createdAt |
| evaluation devices | device, characteristic, criterion, score |
| evaluation platforms | thesisTable, platform, confidenceTier, characteristic, score |

`npm run verify` checks every question against the research workbook and takes its path as an
argument. That workbook is not published here.

## Layout

```
source/           all logic: questions, rules, scoring, pages. Pasted into n8n Code nodes
scripts/          build, deploy, and the check that proves questions against the workbook
tests/            the test suite, run against the same text that ships
documentation/    the model, the questions, the rules, the architecture
configuration/    table and credential IDs of your own instance
data/             hardware and software evaluation scores, and the thesis they come from
prompts/          the system prompt for the report summary
styles/           CSS for the forms and the pages
```

## Licence

Code: [MIT](LICENSE).

The assessment questions and rules come from the research instrument of the paper above. They are
included so the tool can be read and reproduced, and they remain with their authors.

The evaluation scores in [`data/`](data/) and the thesis in [`data/thesis.pdf`](data/thesis.pdf)
are Faikar Zakky Haidar's work and remain with him. [`data/README.md`](data/README.md) says how to
cite them.
