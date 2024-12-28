# Testing Plan & CI Pipeline

## 1. Overview

We have a single Django backend (using the MVT pattern) and a React frontend. Our goal is to keep testing straightforward yet comprehensive. Because this is a team project, everyone will contribute to writing tests, reviewing pull requests, and maintaining the Continuous Integration (CI) pipeline.

---

## 2. Testing Plan

### 2.1. Unit Tests

#### Backend (Django)
- **Tool**: Django’s built-in test framework (with `TestCase`).
- **Focus Areas**:
  - **Models**: Checking fields, validation, and relationships (e.g., foreign keys).
  - **Views**: Making sure each endpoint returns correct HTTP status codes and data.
  - **Utility Functions**: Any custom logic outside models or views.
- **Team Role**: We’ll split up the models among members responsible for each feature (e.g., user auth, product inventory). Everyone must write at least one test per new piece of functionality.

#### Frontend (React)
- **Tool**: Jest (possibly with React Testing Library).
- **Focus Areas**:
  - **React Components**: Proper rendering, prop handling, and state updates.
  - **Event Handlers**: Ensuring clicks, form submissions, and data fetches behave correctly.
- **Team Role**: Whenever someone merges a new component, they’re responsible for writing (or updating) the Jest tests for it.

### 2.2. Integration Tests

#### Backend Integration
- We will check how views interact with models (e.g., saving and retrieving data correctly), and verify URL routing.
- **Example**: Testing that creating a new user record via `/register/` saves in the database and returns the correct response.

#### Frontend Integration
- We’ll mock the Django API endpoints to confirm our React components handle success and error states as expected.
- **Example**: Test how the `fetchProducts()` call populates a product list component.

### 2.3. End-to-End (E2E) Tests (Time-Permitting)

- We’d like to add Cypress (or Selenium) to simulate user journeys—e.g., registering, logging in, posting data, and logging out.
- If time or resources are tight, we’ll focus on at least one critical path (like sign-up → login → basic actions) to confirm major flows aren’t broken.


### 2.4. Performance Testing (Optional)

- We know load testing can be done with tools like Locust, but given our scope, we might prioritize this after stabilizing core features.

---

## 3. Continuous Integration (CI)

### 3.1. Overview

- We’re setting up a **GitHub Actions** pipeline so that every push or pull request triggers:
  1. A full test run (backend + frontend).
  2. A code style/lint check.

### 3.2. Workflow Breakdown

1. **Install Dependencies**  
   - **Backend**: Create/activate a virtual environment and install dependencies (`pip install -r requirements.txt`).  
   - **Frontend**: Install Node modules (`npm install` or `yarn`).

2. **Linting**  
   - **Backend**: Use `flake8` or `pylint` for Python code consistency.  
   - **Frontend**: Use `eslint` to maintain style guidelines and reduce bugs.

3. **Run Tests**  
   - **Backend**: `python manage.py test` (or `pytest`).  
   - **Frontend**: `npm test` (running Jest).  
   - We plan to set a coverage threshold (e.g., **80%**) to catch untested code before merging.

4. **(Optional) E2E Tests**  
   - If included, run Cypress with a local test server hosting Django and a local instance of the React app.

5. **Quality Gates**  
   - If tests fail or coverage is below our threshold, the pull request is blocked from merging until issues are fixed.

6. **Notifications**  
   - GitHub sends an automatic pass/fail status on each pull request.  
   - The team also gets Slack or email alerts when builds fail, so we can fix issues quickly.

### 3.3. Deployment (Future Plan)

- Once all tests pass, we aim to add an optional step for automatic deployment to a staging server. This may involve Docker or platforms like Heroku/AWS.
- For now, our priority is ensuring local builds are stable.

---

## 4. Team Responsibilities

- **Writing Tests**: Everyone writes tests for the features they develop.  
- **Reviewing PRs**: At least one other person reviews tests to ensure clarity and coverage.  
- **Monitoring CI**: If a build fails, the developer who owns that feature is responsible for fixing it quickly.

---

## 5. Summary

This testing and CI plan ensures each new feature—whether it’s a Django view or a React component—is covered by unit and integration tests. By automating checks in GitHub Actions and enforcing coverage thresholds, we keep technical debt low and maintain a stable product. Our shared approach to test-writing and code review means we’re all accountable for quality at every stage.
