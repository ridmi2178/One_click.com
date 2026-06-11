# Test Cases — One-Click.com (E-Commerce Platform)
**Author:** N. Ridmi Ahinshika De Silva  
**Stack:** PHP + MySQL  
**Tools:** Postman, Manual Testing  
**Methodology:** Agile  

---

## Module: Product Catalog

| TC ID | Test Case | Pre-conditions | Steps | Expected Result | Status | Priority |
|-------|-----------|----------------|-------|-----------------|--------|----------|
| TC-OC-001 | All products displayed on homepage | App running | 1. Open homepage | All products shown with name, image, price | ✅ Pass | High |
| TC-OC-002 | Product search works | Products exist | 1. Enter product name in search 2. Press Enter | Matching products displayed | ✅ Pass | High |
| TC-OC-003 | Category filter works | Multiple categories exist | 1. Select a category from filter | Only products in that category shown | ✅ Pass | High |
| TC-OC-004 | Product detail page loads | Products listed | 1. Click any product | Product page with description, price, images shown | ✅ Pass | High |

---

## Module: Shopping Cart

| TC ID | Test Case | Pre-conditions | Steps | Expected Result | Status | Priority |
|-------|-----------|----------------|-------|-----------------|--------|----------|
| TC-OC-005 | User can add product to cart | Product page open | 1. Click Add to Cart | Product appears in cart with quantity 1 | ✅ Pass | High |
| TC-OC-006 | Cart quantity can be updated | Product in cart | 1. Go to Cart 2. Change quantity to 3 | Quantity updated, total recalculated | ✅ Pass | High |
| TC-OC-007 | Product can be removed from cart | Product in cart | 1. Go to Cart 2. Click Remove on item | Item removed, cart updated | ✅ Pass | Medium |
| TC-OC-008 | Cart total is correct | Multiple items in cart | 1. Add multiple items 2. Check total | Total equals sum of all prices x quantities | ✅ Pass | High |

---

## Module: Payment

| TC ID | Test Case | Pre-conditions | Steps | Expected Result | Status | Priority |
|-------|-----------|----------------|-------|-----------------|--------|----------|
| TC-OC-009 | Payment form loads at checkout | Items in cart, user logged in | 1. Click Proceed to Checkout | Payment form shown with order summary | ✅ Pass | High |
| TC-OC-010 | Payment with valid card succeeds | Payment page open | 1. Enter valid card details 2. Click Pay Now | Order confirmed, confirmation page shown | ✅ Pass | High |
| TC-OC-011 | Invalid card number rejected | Payment page open | 1. Enter invalid card number 2. Click Pay Now | Error: Invalid card details | ✅ Pass | High |
| TC-OC-012 | Empty payment fields validated | Payment page open | 1. Leave all payment fields blank 2. Click Pay Now | Validation errors for required fields | ✅ Pass | High |

---

## Module: Order Processing

| TC ID | Test Case | Pre-conditions | Steps | Expected Result | Status | Priority |
|-------|-----------|----------------|-------|-----------------|--------|----------|
| TC-OC-013 | Order confirmation shown after payment | Valid payment submitted | 1. Complete payment | Order ID shown, confirmation page displayed | ✅ Pass | High |
| TC-OC-014 | Order appears in order history | Order completed | 1. Go to My Orders | New order listed with correct details and status | ✅ Pass | High |
| TC-OC-015 | Admin receives new order | Order placed by customer | 1. Login as admin 2. Go to Orders | New order visible in admin panel | ✅ Pass | High |

---

## Module: API Testing (Postman)

| TC ID | Endpoint | Method | Test Case | Body | Expected Result | Status | Priority |
|-------|----------|--------|-----------|------|-----------------|--------|----------|
| TC-OC-016 | /api/products | GET | Returns all products | — | Status 200, product array | ✅ Pass | High |
| TC-OC-017 | /api/cart | POST | Adds item to cart | `{productId, quantity}` | Status 201, cart updated | ✅ Pass | High |
| TC-OC-018 | /api/orders | POST | Places order from cart | `{cartId, paymentDetails}` | Status 201, order created | ✅ Pass | High |
| TC-OC-019 | /api/orders | GET | Returns all user orders | Auth token | Status 200, orders array | ✅ Pass | High |

---

## Module: Regression Testing

| TC ID | Test Case | Steps | Expected Result | Status | Priority |
|-------|-----------|-------|-----------------|--------|----------|
| TC-OC-020 | Add to cart works after catalog update | 1. Search product 2. Add to cart 3. Verify in cart | Item correctly added to cart | ✅ Pass | High |

---

**Total Test Cases: 20**  
**Pass: 20 | Fail: 0**
