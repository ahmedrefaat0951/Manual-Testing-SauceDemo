# Special Accounts Test Suite

This test suite covers the predefined user accounts provided by SauceDemo that exhibit account-specific behavior.

The primary functional and UI test suites were executed using `standard_user` as the baseline account. This suite focuses on behaviors that are specific to, or meaningfully affected by, the respective user accounts and avoids duplicating the baseline test coverage.

# Account: `locked_out_user` — Test Cases

## TC-044 — Verify Locked-Out User Cannot Log In

**Preconditions:** User is on the SauceDemo login page.

### Test Data

* Username: `locked_out_user`
* Password: `secret_sauce`

### Steps

1. Enter the username.
2. Enter the password.
3. Click the **Login** button.

### Expected Result

The user is not logged in, and the following error message is displayed:

> **Epic sadface: Sorry, this user has been locked out.**

### Actual Result

The user was not logged in, and the following error message was displayed:

> **Epic sadface: Sorry, this user has been locked out.**

### Status

**PASS ✅**

# Account: `problem_user` — Test Cases

## TC-045 — Verify Product Sorting

**Preconditions:** User is logged in as `problem_user` and is on the Products page.

### Test Data

* Sorting options:

  * `Name (Z to A)`
  * `Price (low to high)`
  * `Price (high to low)`

### Steps

1. Open the **Sort** dropdown.
2. Select **Name (Z to A)**.
3. Verify the product order.
4. Repeat steps 1–3 for **Price (low to high)** and **Price (high to low)**.

### Expected Result

The products are reordered according to the selected sorting option.

### Actual Result

The selected sorting options did not change the product order. The products remained in **Name (A to Z)** order.

### Status

**FAIL ❌**

## TC-046 — Verify Products Can Be Added to Cart

**Preconditions:** User is logged in as `problem_user` and is on the Products page.

### Test Data

* Products:

  * `Sauce Labs Backpack`
  * `Sauce Labs Bike Light`
  * `Sauce Labs Bolt T-Shirt`
  * `Sauce Labs Fleece Jacket`
  * `Sauce Labs Onesie`
  * `Test.allTheThings() T-Shirt (Red)`

### Steps

1. Click the **Add to cart** button for each product.
2. Observe the button and the Cart icon state after each attempt.

### Expected Result

Each selected product is added to the Cart.

### Actual Result

* `Sauce Labs Backpack`, `Sauce Labs Bike Light`, and `Sauce Labs Onesie` were added to the Cart successfully.
* `Sauce Labs Bolt T-Shirt`, `Sauce Labs Fleece Jacket`, and `Test.allTheThings() T-Shirt (Red)` were not added to the Cart.

### Status

**FAIL ❌**

## TC-047 — Verify Products Can Be Removed from Cart

**Preconditions:** User is logged in as `problem_user` and is on the Products page with the following products added to the Cart:

* `Sauce Labs Backpack`
* `Sauce Labs Bike Light`
* `Sauce Labs Onesie`

### Steps

1. Click the **Remove** button for each product.
2. Observe the button and the Cart icon state after each attempt.

### Expected Result

Each selected product is removed from the Cart, and the corresponding **Remove** button changes to **Add to cart**.

### Actual Result

The selected products were not removed from the Cart. The **Remove** buttons remained unchanged, and the Cart icon continued to display a count of **3**.

### Status

**FAIL ❌**

## TC-048 — Verify Product Title Navigation

**Preconditions:** User is logged in as `problem_user` and is on the Products page.

### Test Data

- Product titles:
  - `Sauce Labs Backpack`
  - `Sauce Labs Bike Light`
  - `Sauce Labs Bolt T-Shirt`
  - `Sauce Labs Fleece Jacket`
  - `Sauce Labs Onesie`
  - `Test.allTheThings() T-Shirt (Red)`

### Steps

1. Click each product title individually, following the order in the Test Data list.
2. Observe the resulting product details page.
3. Navigate back to the Products page before proceeding to the next product.

### Expected Result

The product titles navigate to the correct product details pages.

### Actual Result

The product titles navigated to incorrect product details pages or an error page, as shown below:

| Product Title Clicked | Resulting Page |
|---|---|
| `Sauce Labs Backpack` | `Sauce Labs Fleece Jacket` |
| `Sauce Labs Bike Light` | `Sauce Labs Bolt T-Shirt` |
| `Sauce Labs Bolt T-Shirt` | `Sauce Labs Onesie` |
| `Sauce Labs Fleece Jacket` | `ITEM NOT FOUND` |
| `Sauce Labs Onesie` | `Test.allTheThings() T-Shirt (Red)` |
| `Test.allTheThings() T-Shirt (Red)` | `Sauce Labs Backpack` |

### Status

**FAIL ❌**

## TC-049 — Verify Product Images

**Preconditions:** User is logged in as `problem_user` and is on the Products page.

### Steps

1. Observe the image displayed for each product.
2. Compare each image with its corresponding product.

### Expected Result

Each product displays the correct image corresponding to its name.

### Actual Result

The product images displayed a pug holding a tennis ball instead of the expected product images.

### Status

**FAIL ❌**

---

## TC-050 — Verify Product Title Navigation from Cart

**Preconditions:** User is logged in as `problem_user`, is on the Cart page and the three products that can be successfully added to the cart are present.

### Steps

1. Locate a product in the Cart.
2. Click its product title.
3. Observe the resulting Product Details page.
4. Return to the Cart page.
5. Repeat for the remaining products.

### Expected Result
Clicking each product title should navigate to the corresponding Product Details page, displaying the correct product information.

### Actual Result
Clicking each product title navigated to an incorrect Product Details page. The resulting pages displayed different product names, descriptions, and prices.

| Product title clicked | Resulting page | Resulting price |
|---|---|---|
| Sauce Labs Backpack ($29.99) | Sauce Labs Fleece Jacket | $49.99 |
| Sauce Labs Bike Light ($9.99) | Sauce Labs Bolt T-Shirt | $15.99 |
| Sauce Labs Onesie ($7.99) | Test.allTheThings() T-Shirt (Red) | $15.99 |

### Status

**FAIL ❌**

### Scope Note

Only the three products that can be successfully added to the cart are included. The remaining three products are excluded due to the Add to Cart defect documented in BUG-007.

---

## TC-051 — Verify Checkout Customer Information Fields Accept Input Independently

**Preconditions:** User is logged in as `problem_user`, has at least one product added to the Cart, and is on the Checkout: Your Information page.

**Test Data:**

- First Name: `Ahmed`
- Last Name: `Refaat`
- ZIP/Postal Code: `1234`

### Steps

1. Enter `Ahmed` in the First Name field.
2. Click the Last Name field.
3. Enter `Refaat` one character at a time.
4. Observe the First Name and Last Name fields while entering the text.
5. Enter `1234` in the ZIP/Postal Code field.
6. Observe the values displayed in all three fields.

### Expected Result

- The First Name field retains the value `Ahmed`.
- The Last Name field retains the value `Refaat`.
- The ZIP/Postal Code field retains the value `1234`.

### Actual Result

- The First Name field initially accepted and displayed `Ahmed`.
- When entering `Refaat` in the Last Name field, each keystroke replaced the existing value in the First Name field.
- The First Name field displayed only the most recently entered character from the last name field.
- The Last Name field remained empty throughout the process.
- The ZIP/Postal Code field accepted and displayed `1234`.

### Status

**FAIL ❌**

# Account: `error_user` — Test Cases

## TC-052 — Verify Product Sorting

**Preconditions:** User is logged in as `error_user` and is on the Products page.

### Test Data

- Sorting options:
  - `Name (Z to A)`
  - `Price (low to high)`
  - `Price (high to low)`

### Steps

1. Open the Sort dropdown.
2. Select Name (Z to A).
3. Observe the resulting browser alert and product order.
4. Dismiss the alert.
5. Repeat steps 1–4 for Price (low to high) and Price (high to low).

### Expected Result

The products are reordered according to the selected sorting option.

### Actual Result

Selecting any of the three sorting options triggered a browser alert displaying the following message:

> Sorting is broken! This error has been reported to Backtrace.

After dismissing the alert, the selected sorting option remained Name (A to Z), and the product order remained unchanged.

### Status

**FAIL ❌**

## TC-053 — Verify Products Can Be Added to Cart

**Preconditions:** User is logged in as `error_user` and is on the Products page.

### Test Data

- Products:
  - `Sauce Labs Backpack`
  - `Sauce Labs Bike Light`
  - `Sauce Labs Bolt T-Shirt`
  - `Sauce Labs Fleece Jacket`
  - `Sauce Labs Onesie`
  - `Test.allTheThings() T-Shirt (Red)`

### Steps

1. Click the **Add to cart** button for each product.
2. Observe the button and the Cart icon state after each attempt.

### Expected Result

Each selected product is added to the Cart.

### Actual Result

- `Sauce Labs Backpack`, `Sauce Labs Bike Light`, and `Sauce Labs Onesie` were added to the Cart successfully.
- `Sauce Labs Bolt T-Shirt`, `Sauce Labs Fleece Jacket`, and `Test.allTheThings() T-Shirt (Red)` were not added to the Cart.

### Status

**FAIL ❌**

## TC-054 — Verify Products Can Be Removed from Cart

**Preconditions:** User is logged in as `error_user` and is on the Products page with the following products added to the Cart:

- `Sauce Labs Backpack`
- `Sauce Labs Bike Light`
- `Sauce Labs Onesie`

### Steps

1. Click the **Remove** button for each product.
2. Observe the button and the Cart icon state after each attempt.

### Expected Result

Each selected product is removed from the Cart, and the corresponding **Remove** button changes to **Add to cart**.

### Actual Result

The selected products were not removed from the Cart. The **Remove** buttons remained unchanged, and the Cart icon continued to display a count of **3**.

### Status

**FAIL ❌**

## TC-055 — Verify Product Descriptions on Product Details Pages

**Preconditions:** User is logged in as `error_user` and is on the Products page.

### Test Data

- Products:
  - `Sauce Labs Backpack`
  - `Sauce Labs Bike Light`
  - `Sauce Labs Bolt T-Shirt`
  - `Sauce Labs Fleece Jacket`
  - `Sauce Labs Onesie`
  - `Test.allTheThings() T-Shirt (Red)`

### Steps

1. Open each product's **Product Details** page by clicking its title.
2. Observe the product description on each page.

### Expected Result

Each **Product Details** page displays the corresponding product description.

### Actual Result

The product descriptions were missing from all six **Product Details** pages.

### Status

**FAIL ❌**

## TC-056 — Verify Customer Information Fields Accept Input

**Preconditions:** User is logged in as `error_user`, has products in the Cart, and is on the Checkout: Your Information page.

### Test Data

- First Name: `Ahmed`
- Last Name: `Refaat`
- ZIP Code: `1234`

### Steps

1. Enter `Ahmed` in the First Name field.
2. Attempt to enter `Refaat` in the Last Name field.
3. Enter `1234` in the ZIP Code field.
4. Observe the field values.

### Expected Result

All customer information fields accept the entered values.

### Actual Result

The First Name and ZIP Code fields accepted their respective values. However, the Last Name field did not accept any input, whether entered manually or through Google Autofill.

### Status

**FAIL ❌**

## TC-057 — Verify Checkout Requires Customer Information

**Preconditions:** User is logged in as `error_user`, has products in the Cart, and is on the Checkout: Your Information page.

### Test Data

- First Name: `Ahmed`
- Last Name: *(Empty)*
- ZIP Code: `1234`

### Steps

1. Enter `Ahmed` in the First Name field.
2. Leave the **Last Name** field empty.
3. Enter `1234` in the ZIP Code field.
4. Click **Continue**.
5. Observe the resulting page.

### Expected Result

The user should remain on the **Checkout: Your Information** page, and a validation message should indicate that the **Last Name** field is required.

### Actual Result

Clicking **Continue** proceeded to the **Checkout: Overview** page despite the **Last Name** field being empty.

### Status

**FAIL ❌**

## TC-058 — Verify Checkout Can Be Completed

**Preconditions:** User is logged in as `error_user`, has products in the Cart, and is on the Checkout: Overview page.

### Steps

1. Click the **Finish** button.
2. Observe the resulting page and checkout status.

### Expected Result

The checkout process is completed, and the **Checkout: Complete** page is displayed with an order confirmation message.

### Actual Result

Clicking the **Finish** button had no effect. The user remained on the **Checkout: Overview** page, and no order confirmation or completion message was displayed.

### Status

**FAIL ❌**
