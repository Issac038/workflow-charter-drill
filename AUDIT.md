# Repository Audit Report

## 1. Poor Commit Messages

**Evidence:**  
Commit `dc08234` → `...`

**Problem:**  
The commit message gives no information about what was changed.

**Risk:**  
Developers cannot trace bugs or understand code history during debugging.

---

## 2. Unclear Branch Naming

**Evidence:**  
Branch `johns-feature`

**Problem:**  
Branch names are inconsistent and do not follow any naming convention.

**Risk:**  
Makes collaboration difficult and causes confusion in large teams.

---

## 3. Temporary Work Branches Used in Production

**Evidence:**  
Branch `wip-payments`

**Problem:**  
A work-in-progress branch was merged into main.

**Risk:**  
Incomplete or unstable code can reach production.

---

## 4. Direct Commits to Main Branch

**Evidence:**  
Commit `7753c0d` → `add tax to total`

**Problem:**  
Changes were committed directly to main instead of using pull requests.

**Risk:**  
No review process increases chances of production bugs.

---

## 5. No Pull Request Standards

**Evidence:**  
Missing file `.github/PULL_REQUEST_TEMPLATE.md`

**Problem:**  
No standard format exists for developers opening pull requests.

**Risk:**  
Code reviews become inconsistent and important details may be missed.