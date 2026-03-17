# AMAZON-QA Portfolio

## Overview

This repository contains a complete QA portfolio for **Amazon website features**. It demonstrates **manual testing** skills including **requirements analysis, test planning, test case execution, bug reporting, and test summary reporting**.  

Features tested:  
1. **Login** – Validates user authentication functionality.  
2. **Search** – Validates product search functionality and result accuracy.  
3. **Cart** – Validates adding, updating, and removing products from the cart.  

All tests were executed using **manual testing techniques** on **Windows 11** with **Google Chrome**.


---

## Test Environment

1. **Operating System:** Windows 11  
2. **Browser:** Google Chrome  
3. **Internet Connection:** Stable broadband  
4. **Tools Used:** Chrome DevTools, Microsoft Excel  

---

## Testing Approach

All features were tested manually following these steps:  

1. **Requirement Analysis:** Understanding functional and non-functional requirements.  
2. **Test Planning:** Defining scope, objectives, entry/exit criteria, and deliverables.  
3. **Test Scenarios:** Identifying high-level scenarios to cover all possible cases.  
4. **Test Case Design:** Creating 10 detailed test cases per feature, including:
   - Test ID  
   - Test Name  
   - Scenario  
   - Test Data  
   - Pre-Conditions  
   - Post-Conditions  
   - Expected Results  
5. **Execution:** Running test cases on Windows 11 using Chrome.  
6. **Bug Reporting:** Documenting bugs (if any) with detailed description, steps, and status.  
7. **Test Summary:** Summarizing results, observations, limitations, and recommendations.  

---

## Features Tested

### 1. Login

- Valid and invalid credentials
- Empty and invalid input fields
- Password masking
- Error messages validation
- Redirect to homepage on successful login

### 2. Search

- Valid and invalid keywords
- Special characters and long input handling
- Case-insensitive search
- Auto-suggestions
- Navigation to product page from search results

### 3. Cart

- Adding single and multiple products
- Updating quantity of products
- Removing products
- Viewing cart summary and total price
- Navigation to checkout page

---

## Test Coverage Summary

| Feature | Test Cases | Bugs Found | Status |
|---------|-----------|------------|--------|
| Login   | 10        | 0          | Pass   |
| Search  | 10        | 0          | Pass   |
| Cart    | 10        | 0          | Pass   |

---

## Observations

1. All test cases passed successfully for the tested scope.  
2. No critical defects were identified.  
3. System behavior is consistent and stable under tested conditions.  
4. Limitations include:
   - Backend logic verification not performed  
   - Performance/load testing not performed  
   - Promotions, discounts, and regional variations not covered  

---

## Recommendations

1. Conduct **backend and database validation** for login and cart features.  
2. Perform **security testing** for login and input handling.  
3. Conduct **performance and load testing** for search and cart under high traffic.  
4. Extend testing for **promotions, discounts, and regional content variations**.  

---

## Conclusion

This QA portfolio demonstrates thorough manual testing of Amazon’s core features. It includes **requirements analysis, test planning, detailed test cases, bug reporting, and test summary reports**. This repository can be used as a reference for **entry-level QA or SDET positions**.

---

**Author:** Kashaf Eman  
**Role:** QA Engineer (Manual Testing)
