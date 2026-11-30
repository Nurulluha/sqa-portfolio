# Software Quality Assurance (SQA) Internship Portfolio

A practical QA engineering portfolio demonstrating manual test documentation, automated UI testing, and REST API validation.

## Repository Structure
* **`docs/`** — Manual testing artifacts including a structured [Test Plan](docs/test-plan.md) and a reproducible [Bug Report](docs/bug-report.md) for SauceDemo.
* **`ui-tests/`** — Automated end-to-end browser login tests built with **Playwright** (`login.spec.js`).
* **`api-tests/`** — Exported **Postman** collection (`ReqRes API Tests.postman_collection.json`) with automated JavaScript assertions verifying HTTP status codes and JSON response schemas.

## How to Run the UI Tests
```bash
cd ui-tests
npm install
npx playwright test
```bash
cd ~/qa-portfolio/ui-tests && npx playwright test
cd ~/qa-portfolio
git init
git add .
git commit -m "Add SQA portfolio: test plan, bug report, Playwright UI tests, and Postman API collection"
git branch -M main
git remote add origin https://github.com/<luha_1>/sqa-internship-portfolio.git
git push -u origin main
cat << 'EOF' > .gitignore
node_modules/
test-results/
playwright-report/
