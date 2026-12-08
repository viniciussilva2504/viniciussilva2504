<!--
DRAFT for repo: viniciussilva2504/viniciussilva2504 (profile README). Not published.
Every number below was measured on 8 Dec 2026 from the repos/CI (see PLAN.md, "Verified facts").
-->

<h1 align="center">Vinicius Jesus da Silva</h1>
<h3 align="center">QA Engineer | Test Automation | API Testing | Cypress | Selenium | Python</h3>

<p align="center">
  Porto, Portugal · open to junior QA / QA automation roles<br/>
  <a href="https://www.linkedin.com/in/vjsilva2504/">LinkedIn</a> ·
  <a href="https://portfolio-ebon-nine-95.vercel.app/">Portfolio site</a> ·
  <a href="https://github.com/viniciussilva2504/QA-Portfolio">QA-Portfolio (index of my work)</a>
</p>

---

## About

QA engineer (TripleTen QA Engineering, completed Oct 2026) with a Python and web-development background. I design test cases, automate web, API and mobile checks, and write defect reports that say what was observed and what was not.

New here? Start with **[QA-Portfolio](https://github.com/viniciussilva2504/QA-Portfolio)**. It is a map of my test plans, test cases, bug investigations, API tests, automation and CI, with links to the real repos.

## What I work with

| Area | Tools (where you can see them) |
|---|---|
| Test automation (web) | **Cypress** · **Selenium WebDriver + pytest + Page Object Model** · Playwright (Python/TS) |
| API testing | **Postman / Newman** (CI) · Python (pytest, Django test client) · Swagger/OpenAPI reading |
| Mobile | Appium + pytest (Android) |
| CI | **GitHub Actions** (Newman, Cypress, Django + PostgreSQL) |
| Test design & docs | Test plans, test cases, risk-based analysis, bug reports with evidence |
| Also | SQL · Python · JavaScript/TypeScript · Git · Linux |

## Featured work

| Project | What it shows | Proof |
|---|---|---|
| [**ant.social** (social_media_API)](https://github.com/viniciussilva2504/social_media_API) | A Django social network with **no feed algorithm**, tested end to end: 161 automated tests green in GitHub Actions (PostgreSQL), a 99-case manual suite, 18 scenarios, 12 documented findings | [PAC test-plan workbook](https://github.com/viniciussilva2504/social_media_API/blob/HEAD/docs/PAC_Suite_de_Testes_ant_social.xlsx) |
| [**Restful-Booker API tests**](https://github.com/viniciussilva2504/Restful-Booker_API_Postman) | Postman + Newman suite: 34 requests, 87 assertions, JSON-schema checks, data-driven run, daily scheduled CI, documented API quirks | CI badge + HTML report artifact |
| [**Agenda de Contatos — Cypress**](https://github.com/viniciussilva2504/teste_Cypress_AgendaDeContatos) | 10 Cypress E2E tests (create/edit/delete, negative cases, mobile viewport) with `cy.intercept` request assertions | GitHub Actions |
| [**Urban Scooter automation**](https://github.com/viniciussilva2504/Urban_Scooter_Automation) | Selenium + pytest + POM for web flows, plus API and Appium Android tests, all derived from a test-case workbook | Demo GIFs, JUnit reports |
| [**OpenClaw account-deletion QA case study**](https://github.com/viniciussilva2504/OpenClaw_Account_Deletion_QA_Project) | A bug investigation: report, test plan, evidence, and an explicit statement of what the evidence does *not* prove | Evidence folder + Playwright checks |
| [**Urban Routes automation**](https://github.com/viniciussilva2504/Urban_Routes_Automation) | Selenium + pytest + POM booking flow, 12 cases including negative checks | Demo GIF |

More: [Urban.Grocers_Postman](https://github.com/viniciussilva2504/Urban.Grocers_Postman) (API collection with CI) · [ZU_Python_Automation](https://github.com/viniciussilva2504/ZU_Python_Automation) (Appium onboarding check with screen recording).

## How I test

- **Risk first.** I read the code and docs, list what can hurt users, then write cases.
- **Evidence over claims.** Where I could not reproduce something, the README says so.
- **Document mismatches.** My ant.social suite found places where the README promised JWT and a followed-only feed while the code did something else.
- **Automate what repeats**, keep exploratory time for what doesn't.

## Next

- Run the full manual regression of ant.social and automate its books/trade module (the known coverage gap).
- Add a Cypress Page Object framework and a pytest + requests API framework to the [QA-Portfolio roadmap](https://github.com/viniciussilva2504/QA-Portfolio#roadmap).

## Education & languages

TripleTen — QA Engineering (completed Oct 2026) · Portuguese (native) · English (C1) · Spanish (B2)

<!-- Intentionally not listed: TestRail, Zephyr, Azure DevOps, Jira (no evidence in my repos). -->
