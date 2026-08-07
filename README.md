# Online Book Store – Assignment 1: Requirement Analysis 

## 📚 Project Overview

This project contains the **Requirement Analysis** for an Online Book Store.

The Online Book Store is a website where users can browse, search, and purchase books online. The main goal is to provide users with an easy and smooth shopping experience, from finding a book to completing the payment.

The basic workflow is:

**Browse/Search Books → View Book Details → Add to Cart → Checkout → Payment → Order Confirmation**

Users can also create an account, log in, and manage their profile and orders.

---

## 🎯 Project Objectives

The main objectives of this requirement analysis are to:

* Understand the business goal of the Online Book Store.
* Identify the main system workflows.
* Define functional requirements.
* Define non-functional requirements.
* Create user stories.
* Create acceptance criteria using Gherkin syntax.
* Organize the requirements into a structured project document.

---

## ⚙️ Functional Requirements

The system shall provide the following functionality:

* User registration using name, email, and password.
* User login using email and password.
* Book browsing and searching by:

  * Title
  * Author
  * Category
* Display complete book information including:

  * Price
  * Description
  * Availability
* Add books to the shopping cart.
* Remove books from the shopping cart.
* Checkout and payment using available payment methods.
* Send an order confirmation after a successful purchase.

---

## 🔒 Non-Functional Requirements

### Performance

The website should load book search results within **3 seconds** under normal traffic.

### Security

User information, including passwords and payment details, must be stored and transmitted securely.

### Usability

The website should have a simple and clear layout so users can easily find books without requiring training.

### Availability

The system should be available **24/7** with minimum downtime for maintenance.

---

## 👤 User Stories

Examples of the user stories defined for the system include:

* **As a new visitor**, I want to create an account, so that I can save my details and track my orders.
* **As a registered user**, I want to log in to my account, so that I can access my order history and saved items.
* **As a customer**, I want to search for a book by title or author, so that I can quickly find the book I need.
* **As a customer**, I want to view detailed information about a book, so that I can decide whether to buy it.
* **As a customer**, I want to add books to my cart, so that I can buy multiple books in one order.
* **As a customer**, I want to remove a book from my cart, so that I can change my order before checkout.
* **As a customer**, I want to pay for my order securely, so that I can complete my purchase with confidence.

---

## ✅ Acceptance Criteria

Acceptance criteria were written using **Gherkin syntax**.

### User Registration

```gherkin
Scenario: User registration
Given the user is on the registration page
When the user enters valid details and submits the form
Then the system should create a new account and log the user in
```

### Search for a Book

```gherkin
Scenario: Search for a book
Given the user is on the bookstore homepage
When the user searches for a book by title
Then the system should display relevant search results
```

### View Book Details

```gherkin
Scenario: View book details
Given the user has searched for a book
When the user clicks on a book from the search results
Then the system should display the full details of that book
```

### Add Book to Cart

```gherkin
Scenario: Add book to cart
Given the user is viewing a book's details
When the user clicks "Add to Cart"
Then the book should be added to the user's shopping cart
```

### Remove Book from Cart

```gherkin
Scenario: Remove book from cart
Given the user has items in the shopping cart
When the user clicks "Remove" on an item
Then the item should be deleted from the cart
```

### Checkout and Payment

```gherkin
Scenario: Checkout and payment
Given the user has items in the cart
When the user proceeds to checkout and enters valid payment details
Then the system should process the payment and confirm the order
```

These scenarios cover the major user workflows from registration and searching through checkout and payment.

---

## 🏃 Sprint Planning

The project was completed in **two sprints**.

### Sprint 1 – Requirement Understanding & Documentation

**Duration:** 3 Days

Tasks completed:

* Understood the business goal and key workflows.
* Defined the functional requirements.
* Identified non-functional requirements:

  * Performance
  * Security
  * Usability
  * Availability

### Sprint 2 – User Stories, Acceptance Criteria & Submission

**Duration:** 1 Day

Tasks completed:

* Created user stories using the **"As a... I want... so that..."** format.
* Created acceptance criteria using **Gherkin syntax**.
* Organized the work into the final document.
* Submitted the assignment through the **Shine ATS portal**.

---

## 🛠️ Techniques Used

* Requirement Analysis
* Functional Requirements
* Non-Functional Requirements
* User Stories
* Acceptance Criteria
* Gherkin Syntax
* Sprint Planning
* Agile/Scrum Concepts

---

## 👨‍💻 Author

**Muhammad Saim Ovais**



