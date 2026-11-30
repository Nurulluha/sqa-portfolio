# Bug Report: Checkout Last Name Field Overwrites First Name

* **Bug ID:** BUG-001
* **Environment:** Windows 11 | Google Chrome | https://www.saucedemo.com/
* **Account Used:** `problem_user` / `secret_sauce`
* **Severity:** High (Blocks checkout completion)
* **Priority:** High

## Description
When logged in as `problem_user`, typing into the "Last Name" field during checkout overwrites the "First Name" field instead, making it impossible to submit the form.

## Steps to Reproduce
1. Navigate to `https://www.saucedemo.com/`.
2. Log in using username `problem_user` and password `secret_sauce`.
3. Add any item to the cart and click the **Cart** icon.
4. Click **Checkout**.
5. Enter `"Kasun"` into the **First Name** field.
6. Enter `"Perera"` into the **Last Name** field.

## Actual Result
The **Last Name** field remains empty, and the **First Name** field value changes from `"Kasun"` to `"Perera"`. Clicking **Continue** triggers *"Error: Last Name is required"*.

## Expected Result
`"Kasun"` remains in the **First Name** field, `"Perera"` populates the **Last Name** field, and clicking **Continue** proceeds to Checkout Step Two.
