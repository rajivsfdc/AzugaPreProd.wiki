# Salesforce Branching Strategy: Developer → QA → PreProd → Production

## Purpose
This document outlines a clear Git branching strategy for Salesforce projects to ensure code quality, traceability, and smooth deployments from development through QA, PreProd, and Production environments.

---

## 1. Branch Types

- **Main (Production) Branch (`main` or `master`):**
  - Reflects the current state of the Production org.
  - Only updated through pull requests (PRs) after successful QA and PreProd validation.

- **PreProd Branch (`preprod`):**
  - Mirrors the PreProd environment.
  - Used for final UAT and release candidate validation before Production deployment.

- **QA Branch (`qa`):**
  - Mirrors the QA environment.
  - Integrates all tested features, bug fixes, and enhancements for system integration and QA testing.

- **Feature Branches (`feature/xyz`):**
  - For individual features, enhancements, or bug fixes.
  - Created from the QA branch.

- **Hotfix Branches (`hotfix/xyz`):**
  - For urgent fixes needed in Production.
  - Created from the `main` branch.

---

## 2. Workflow

### A. Development Phase

1. **Create Feature Branch:**
   - Branch off from `dev`:
     ```
     git checkout dev
     git pull origin dev
     git checkout -b feature/feature-name
     ```
2. **Develop & Test Locally:**
   - Implement changes and unit tests.
   - Commit and push to remote.

3. **Create Pull Request (PR) to QA:**
   - Open a PR from `feature/feature-name` → `qa`.
   - Complete peer review and resolve feedback.
   - Merge only after all checks pass.

### B. QA Phase

1. **QA Testing:**
   - Deploy the latest `qa` branch to the QA Salesforce org.
   - QA team verifies functionality, runs integration and regression tests.
   - Bugs found? Fix in a new feature/bugfix branch from `qa` and repeat the PR process.
   - Approved changes remain in `qa`.

2. **Prepare for PreProd:**
   - When all features/fixes are approved, create a PR from `qa` → `preprod`.

### C. PreProd Phase

1. **UAT and Final Validation:**
   - Deploy `preprod` branch to the PreProd org.
   - Business users perform UAT.
   - Any issues found? Address via bugfix branches from `preprod`, PR into `preprod` and cherry-pick to `qa` if needed.

2. **Release Candidate Lockdown:**
   - Only critical fixes allowed at this stage.

3. **Prepare for Production Release:**
   - Create a PR from `preprod` → `main`.

### D. Production Phase

1. **Production Deployment:**
   - Deploy `main` branch to Production Salesforce org.
   - Tag the release (e.g., `v1.2.3`).

2. **Post-Deployment:**
   - For hotfixes, create a `hotfix/xyz` branch from `main`, PR to `main`, then merge fixes back into `preprod`, `qa`, and `develop` as needed.

---

## 3. Diagram

```mermaid
graph TD
  main((main))
  preprod((preprod))
  qa((qa))
  feature1((feature/xyz))
  hotfix((hotfix/xyz))

  qa -->|branch off| feature1
  feature1 -->|PR & merge| qa
  qa -->|PR & merge| preprod
  preprod -->|PR & merge| main
  main -->|branch off| hotfix
  hotfix -->|PR & merge| main
  hotfix -->|merge| preprod
  hotfix -->|merge| qa
```

---

## 4. Best Practices

- Keep branches up-to-date with their upstream targets (e.g., rebase feature branches with `qa`).
- Use clear, descriptive branch names and PR titles.
- Delete merged branches to reduce clutter.
- Enforce code reviews and automated tests.
- Tag releases on `main` for traceability.
- Document any manual steps required for deployments.

---

## 5. Summary Table

| Environment | Branch    | Purpose                                    | Source for Next Stage    |
|-------------|-----------|--------------------------------------------|--------------------------|
| Developer   | feature/* | Isolated feature or bugfix work            | QA (`qa`)                |
| QA          | qa        | System integration & QA testing            | PreProd (`preprod`)      |
| PreProd     | preprod   | UAT and release candidate validation       | Production (`main`)      |
| Production  | main      | Live codebase deployed to end users        | N/A                      |

---

_Last updated: 2025-09-02_