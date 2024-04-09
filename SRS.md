# Software Requirements Specification for Cake Studio Webpage
***
**Prepared by:**

S.M. Mahedi Hasan (2112370042)

Tanzeem Haque (2131122642)

Md Toufique Raihan (2111737642)

Md. Arifuzzaman Arif (2111593642)

**North South University, Software Engineering (CSE327)**
**8 April 2024**

***

# Chapter 1

## Introduction

The demand for customized and high-quality cakes continues to grow in Dhaka, as the occasions
for celebration and joy are never ending. Cakes are a delectable way to bring about sweetness
into a joyous occasion. So to bring convenience to the celebration of any special occasion, it is
essential to build a system through which a customer can easily and conveniently order their
desired cake. This document specifies the functionalities, requirements and constraints of such a
system that aims to improve the daily operations of Cake Studio, a bakery that sells a variety of
cakes and sweet goods.

### 1.1 Purpose

The purpose of this system is to provide a portal for customers to easily order their desired cakes
for any occasion. It will also streamline order management for Cake Studio and help organize
their daily operations. Cake Studio staff will be able to easily track and take care of orders, and
customers can order from the convenience of their own home instead of having to come to a
shop.

### 1.2 Intended Audience

● Young people who are familiar with web browsing and can order online.

● People in Dhaka city who cannot find the time to go to a physical store due to
scheduling problems or traffic congestion

● People planning large events or parties and require centerpiece cakes

### 1.3 Intended Use

This SRS serves as a blueprint for developing the Cake Studio website. It outlines the
functionalities, features, and constraints that will guide the website's creation. This document is
intended to be used by developers of the website, designers, and Cake Studio personnel.
Developers and designers can use the SRS to make sure that the features they create are
consistent with the needs of the platform. The client can also provide feedback on the product
using the SRS and help improve the website. This document will ensure a consistent development process that delivers a website that meets the needs of both Cake Studio and its
customers.

### 1.4 Product Scope

● Product Catalog: A user-friendly browsing experience for cakes categorized by flavor,
occasion and size. Each cake listing will include high-quality images, detailed
descriptions, and prices.

● Ordering System: A seamless online ordering process where users can add cakes to a
shopping cart, choose delivery or pickup options, and securely enter payment
information to complete their purchase.

● Content Management System (CMS): A user-friendly backend system for the Admin
to manage the website content (cake descriptions, images, prices, etc.).

### 1.5 Risk Definition

● Difficulty in integrating with a secure payment processing gateway.

● Limited adoption of the online ordering system by customers, resulting in lower
than expected sales.

● Scope creep (adding features beyond the initial scope) that could delay completion
or increase costs.

● Issues with website performance across various devices.

# Chapter 2

## Overall Description

The Cake Studio website will provide an easy access platform for users to conveniently order
their desired cakes from the bakery’s delectable collection. They will be able to view the full
catalog, place orders and complete the payment directly from the website. The website can also
be used by admin, who will receive the orders, demarcate them as ongoing or completed, and
they can also update the catalog by adding, removing or changing the prices of cakes. Admin can
also declare discounts on cakes.

## 2.1 User Classes and Characteristics:

The users of this online cake ordering portal will be of the following types:

● Registered User:

  ○ Can view available products and sort by category/flavor

  ○ Can add/remove products to cart

  ○ Can place orders and make payments

  ○ Can reorder previous orders

● Admin:

  ○ Can change/update/remove products and product details

  ○ Has full access to the system

  ○ Can put discounts on cakes

  ○ Will receive orders and mark them as ongoing or done

## 2.2 User Needs

Visitors who are visiting the website for the first time will want to be able to see the product
catalog of Cake Studio. They will need to properly browse through the catalog and sort by their
preferences, such as weight, flavor, anniversary cakes etc. To place an order, however, they will
need to register an account, which they can by signing up through the sign up page or by Google
Authentication. Registered users will be able to reorder cakes they previously ordered.. Admins
will be able to update all aspects of the website (cake prices, new cakes, remove cakes), and they
can view and accept customer orders.

## 2.3 Operating Environment

As the software is web-based, it will work on any device that supports web browsing.
Platform: Java, Spring Boot, Bootstrap
Database: H2 Console Database

## 2.4 Constraints

● The system must work on all HTML5 supported web browsers (Chrome, Edge,
Opera, Firefox etc.)

● The project needs to be developed within a two-month time frame.

## 2.5 Assumptions

● Users can understand the English Language.

● Users have a stable internet connection.

● Users have a device to access the website.

● Users are familiar with web browsing.

# Chapter 3

## Requirements

### 3.1 Functional Requirements

**1.** As a customer

I want to view the menu

so that, I can decide what to order.

**Confirmation :**

• Customer will click on the “Shop” page and view the menu

**2.** As a customer

I want to add items to my cart

so that, I can easily keep track of the products I intend to purchase.

**Confirmation :**

• Customers will receive a confirmation message after selecting an
item, indicating successful addition to the cart.

• Customers can view the cart icon to see the quantity of items selected in
the cart.

• Customers can increase or decrease the quantity of items selected.

**3.** As a customer
I want to proceed to checkout after selecting all the items
so that, I can review my order and provide the necessary information for delivery
and payment.

**Confirmation :**

• Customers will be presented with a summary of selected items and their total
cost upon clicking the "Checkout" button.

• Customers have to provide shipping and payment information.

• Customers can cancel the checkout and go back to view the cart.

• Customers will see an order confirmation screen displaying all the relevant
details upon successful checkout.

**4.** As a customer

I want to Sign up and Login to the system

so that, I can order the items that are available to our system.

**Confirmation:**

• Customers will be presented with a register page, to Sign up their
information in our system. And the information will be saved into our database
for further checking.

• Customers have to provide correct information to login to our
system. So that they can be processed to the ordering stage.

**5.** As an administrator

I want to add items in the menu

so that, it attracts more customers.

**Confirmation:**

• Manager will receive confirmation that the item has been added to the menu.

**6.** As an administrator

I want to delete items in the menu
so that, I can remove the worstly selled items from the menu

**Confirmation:**

• Manager will receive confirmation that the item has been added to the menu.

**7.** As an administrator

I want to edit items in the menu

so that, can update the items on the menu.

**Confirmation:**

• Manager will click on the "Edit Menu"

• Manager will be able to update the item price, name and picture

**8.** As an administrator

I want to view received orders

so that, I can prepare the received orders of the customers.

**Confirmation :**

• Admin will receive a notification whenever an order is placed.

• Admin can view the orders that the customers have placed.

## 3.2 Non Functional Requirements

## Performance Requirements:

• The system will be able to handle large traffic without crashing.

• Response time per feature will be less than 5 seconds.

## Security Requirements:

• Databases must be secure to use.

• Data of the customers/employees must not be vulnerable to data theft.

## Safety Requirements:

• System must not do any miscalculation while confirming orders.

• System will not cause harm to human users.

## Error Handling:

• The System must handle all the expected and unexpected errors in ways
that prevent data loss and long maintenance breaks.

### Appendices

## Appendix A

### Glossary:

**SRS:** A software requirements specification (SRS) is a description of a software system to
be developed. The software requirements specification lays out functional and
non-functional requirements, and it may include a set of use cases that describe user
interactions that the software must provide to the user for perfect interaction.


















