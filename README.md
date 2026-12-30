
# Agile Software Development Assignment

## Project Name: Online Shopping Management System

### Project Description
Online Shopping Management System is a web-based application that allows customers to register, login, search products, add products to cart, make online payments and track orders.

---

# SET A

## 1. Stakeholder Identification

| Sr.No | Stakeholder | Role | Responsibility |
|---|---|---|---|
| 1 | Customer | End User | Register, login and purchase products |
| 2 | Administrator | System Manager | Manage customers, products and orders |
| 3 | Seller | Product Provider | Add products and manage stock |
| 4 | Developer | Software Developer | Develop and test the application |
| 5 | Payment Gateway | Payment Processor | Process online payments |
| 6 | Delivery Partner | Delivery Provider | Deliver products to customers |
| 7 | Customer Support | Support Staff | Solve customer complaints |

## 2. User Story Creation

1. US01: As a customer, I want to register an account so that I can access the shopping system.
2. US02: As a customer, I want to login securely so that I can access my account.
3. US03: As a customer, I want to search products so that I can find products easily.
4. US04: As a customer, I want to add products to cart so that I can purchase multiple items.
5. US05: As a customer, I want to make online payments so that I can complete purchases.
6. US06: As a customer, I want to track orders so that I can know delivery status.
7. US07: As an administrator, I want to manage products so that product information remains updated.
8. US08: As a seller, I want to manage stock so that customers can see product availability.
9. US09: As a customer, I want to rate products so that I can share my experience.
10. US10: As a customer, I want to contact support so that I can solve problems.

---

# SET B

## 1. Acceptance Criteria (Given-When-Then)

### US01 - Customer Registration
- Given: Customer is on the registration page.
- When: Customer enters valid details and clicks Register.
- Then: System creates a new account.

### US02 - Customer Login
- Given: Customer has registered.
- When: Customer enters valid email and password.
- Then: System allows successful login.

### US03 - Search Products
- Given: Customer is on the shopping website.
- When: Customer searches for a product.
- Then: System displays matching products.

### US04 - Add to Cart
- Given: Customer has selected a product.
- When: Customer clicks Add to Cart.
- Then: Product is added to the shopping cart.

### US05 - Online Payment
- Given: Customer has products in the cart.
- When: Customer completes a valid payment.
- Then: System displays payment confirmation.

### US06 - Track Orders
- Given: Customer has placed an order.
- When: Customer opens My Orders.
- Then: System displays delivery status.

## 2. Definition of Ready (DoR)

- [ ] User story is clearly written.
- [ ] Requirements are understood.
- [ ] Acceptance criteria are defined.
- [ ] Required information is available.
- [ ] Dependencies are identified.
- [ ] User story is estimated.
- [ ] Product Owner has approved the story.

## 3. Definition of Done (DoD)

- [ ] All requirements are implemented.
- [ ] Acceptance criteria are fulfilled.
- [ ] Unit testing is completed.
- [ ] Integration testing is completed.
- [ ] No critical bugs remain.
- [ ] Code review is completed.
- [ ] Documentation is updated.
- [ ] Product Owner has approved the work.

---

# SET C

## 1. Agile Board Mapping

Agile Board is used to track the progress of user stories.

### Agile Board Columns

- Backlog: Stories waiting to be selected.
- To Do: Stories ready for development.
- In Progress: Stories currently being developed.
- Review: Stories waiting for testing.
- Done: Stories successfully completed.

### User Story Mapping

| Backlog | To Do | In Progress | Review | Done |
|---|---|---|---|---|
| US09 | US03 | US01 | US02 | US06 |
| US10 | US04 | US07 | US05 | US08 |

### Agile Board Diagram

```mermaid
flowchart TB
    subgraph A["BACKLOG"]
        A1["US09 - Product Rating"]
        A2["US10 - Customer Support"]
    end

    subgraph B["TO DO"]
        B1["US03 - Search Products"]
        B2["US04 - Shopping Cart"]
    end

    subgraph C["IN PROGRESS"]
        C1["US01 - Registration"]
        C2["US07 - Product Management"]
    end

    subgraph D["REVIEW"]
        D1["US02 - Customer Login"]
        D2["US05 - Online Payment"]
    end

    subgraph E["DONE"]
        E1["US06 - Order Tracking"]
        E2["US08 - Stock Management"]
    end

    A --> B --> C --> D --> E
```

---

# CONCLUSION

In this assignment, we studied Agile Software Development using an Online Shopping Management System.

We identified stakeholders, created user stories, prepared acceptance criteria using the Given-When-Then framework, and designed Definition of Ready and Definition of Done checklists.

Finally, we mapped the user stories onto an Agile Board.

Agile methodology helps improve teamwork, manage tasks and deliver quality software.
