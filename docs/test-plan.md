# Test Plan: SauceDemo E-Commerce Checkout Flow

## 1. Objective
Verify that a standard user can log in, browse products, add items to the cart, and complete the checkout process accurately.

## 2. Scope
* **In-Scope:** User authentication (valid/invalid), product sorting, cart management (add/remove), checkout form validation, and order confirmation.
* **Out-of-Scope:** Payment gateway integration (mocked in demo environment), performance/load testing.

## 3. Test Environment
* **Application URL:** https://www.saucedemo.com/
* **OS & Browsers:** Windows 11 (Chrome, Edge)
* **Test Data:** `standard_user` / `secret_sauce`, `locked_out_user` / `secret_sauce`

## 4. Entry & Exit Criteria
* **Entry:** Test environment is accessible; test accounts are active.
* **Exit:** 100% of high-priority test cases executed; zero open Critical/High severity defects.

## 5. Sample Test Cases
| ID | Scenario | Steps | Expected Result |
| :--- | :--- | :--- | :--- |
| TC-01 | Valid Login | Enter `standard_user` and `secret_sauce`, click Login | Redirects to `/inventory.html` |
| TC-02 | Locked User Login | Enter `locked_out_user` and `secret_sauce`, click Login | Displays error: *"Epic sadface: Sorry, this user has been locked out."* |
| TC-03 | Add Item to Cart | Click "Add to cart" on *Sauce Labs Backpack* | Button changes to "Remove"; cart badge updates to `1` |
| TC-04 | Checkout Empty Form | Go to Checkout Step One, leave First Name blank, click Continue | Displays error: *"Error: First Name is required"* |
