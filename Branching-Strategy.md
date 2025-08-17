# Git Branching Strategy

Swift Signals follows a structured and scalable Git branching model tailored for a **microservices architecture** and **continuous integration**.

---

## Summary of Flow
```mermaid
graph TD
  A[feature/*] --> B[microservice/*]
  B --> C[dev]
  C --> D[main]
  E[hotfix] <--> D
  E <--> C
```

---

## Permanent Branches

We maintain the following long-lived branches:

### `main`
- This is the **production-ready** branch.
- All code here must pass all integration and system tests.
- Deployments are made from this branch.

### `dev`
- This is the **integration branch**.
- Used to test the system as a whole before promoting changes to `main`.

### `Microservice Branches`

Each microservice has its own permanent branch:

- `frontend`
- `api-gateway`
- `user-service`
- `intersection-service`
- `simulation-service`
- `optimisation-service`

These branches allow teams to work independently on their respective domains.
(Note: For git development workflow purposes frontend and api-gateway are treated in the same manner as the microservices)

---

## Feature Branches

- Developers create short-lived **feature branches** off of their respective microservice branches:
- Once complete:
  - The feature is merged back into the respective microservice branch.
  - The feature branch is deleted.

--- 
## Hotfix Branches
- A `hotfix` branch is created when urgent fixes are needed in production.
- Typically, it branches off from `main`:
- Apply the fix, then merge back into:
- `main` 
- `dev` (to keep environments in sync)

> Note: If the issue affects unreleased code, consider branching from `dev` instead.

---

## Personalised Git-Aliases
Visit [Git Aliases Documentation](../blob/main/scripts/README.md) to view installation steps and workflow information.

### Feature Workflow:
```bash
# 1. Start new feature
git new-feature '<microservice-name>' '<feature-name>'

# 2. Make your changes and commits
git add .
git commit -m "Meaningful message"

# 3. Sync with parent branch to get latest changes
git feature-sync '<microservice>' '<feature-name>'

# 4. Make more changes and commits
git add .
git commit -m "Meaningful message"

# 5. Sync with parent branch before PR
git prepare-feature-pr '<microservice-name>' '<feature-name>'

# 6. Open PR on GitHub: 
feature/'<microservice-name>'/'<feature-name>' → '<microservice-name>'

# 7. After PR is merged, cleanup
git delete-feature '<microservice-name>' '<feature-name>'
```

--- 

### Microservice Integration with Dev Workflow
```bash
# 1. Update microservice branch with latest dev
git microservice-sync-dev '<microservice>'

# 2. Prepare microservice branch for PR with dev
git prepare-microservice-pr '<microservice-name>'

# 2. Open PR on GitHub: 
'<microservice-name>' → dev

# 3. After PR is merged, pull latest dev
git switch dev
git pull origin dev
```

---

### Hotfix Workflow
```bash
# 1. Create hotfix
git new-hotfix '<hotfix-name>'

# 2. Make fix and commit
git add .
git commit -m "Meaningful message"

# 3. Sync with main to get latest changes
git hotfix-sync '<hotfix-name>'

# 4. Make more changes and commits
git add .
git commit -m "Meaningful message"

# 5. Sync with main before PR
git prepare-hotfix-pr '<hotfix-name>'

# 4. Open PR on GitHub: 
hotfix/'<hotfix-name>' → main

# 5. After merge, cleanup and sync dev
git delete-hotfix '<hotfix-name>'
git checkout dev
git pull origin dev
git merge origin/main  # Sync hotfix to dev
git push origin dev
```

---

## CI/CD Integration

**GitHub Actions** handles automated testing and validation at each stage of our workflow to ensure quality and stability.

| **Merge Direction**          | **Test Type**         | **Requirement** |
|-----------------------------|------------------------|-----------------|
| `feature/*` → `microservice`| Unit / Service Tests   | ✅ Must pass     |
| `microservice` → `dev`      | Integration Tests      | ✅ Must pass     |
| `dev` → `main`              | System / End-to-End Tests | ✅ Must pass |

### Test Enforcement

- Each microservice has its own GitHub Actions workflow that triggers on pull requests.
- If **any tests fail**, the merge is **blocked automatically**.
- Integration tests validate interactions across services once code reaches `dev`.
- System-level tests verify the application as a whole before promoting to `main`.

> **Note**: All tests must complete successfully at each level before proceeding to the next. If any tests fail, the merge is blocked.

---


## Example of Git Branching Strategy Diagram

```mermaid
gitGraph
   commit id: "Initial commit"
   commit id: "v1.0 Release"
   branch dev
   commit id: "Integration setup"

   branch user-service
   checkout user-service
   commit id: "User service base"
   branch feature/user-auth
   commit id: "Add login endpoint"
   checkout user-service
   merge feature/user-auth
   commit id: "Merged login feature"

   checkout dev
   merge user-service
   commit id: "Merged user-service into dev"

   branch simulation-service
   checkout simulation-service
   commit id: "Sim base"
   branch feature/sim-ui
   commit id: "Add UI sync"
   checkout simulation-service
   merge feature/sim-ui
   commit id: "Merged sim feature"

   checkout dev
   merge simulation-service
   commit id: "Merged sim into dev"

   checkout main
   merge dev
   commit id: "Production release"

   branch hotfix/fix-auth
   checkout hotfix/fix-auth
   commit id: "Fix auth bug"
   checkout main
   merge hotfix/fix-auth
   commit id: "Hotfix merged to main"
   checkout dev
   merge hotfix/fix-auth
   commit id: "Hotfix merged to dev"
```
