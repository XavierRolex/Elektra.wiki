# Software Requirements Specification

## Elektra - An E-commerce Website for a Clothing Brand

### Authors:
Nafis Anzum, Sajed Junaid, Moeen Huda, Sadia Khan Nova, Farhadul Hasan Nayon, Israt Zaman  

**Date:** February 2025

---

## 1. Introduction  

### 1.1 Purpose  
Elektra aims to provide fashion-conscious consumers with an accessible, trendy, and convenient shopping platform. It serves both customers looking for stylish clothing and business owners who want to expand their brand reach online.  

### 1.2 Intended Audience  
#### 1.2.1 Administrators  
- They will use the SRS to understand system requirements, deployment considerations, and potential administrative tasks associated with the Online shopping System.  

#### 1.2.2 Business Analysts (BAs)  
- The SRS provides detailed information about the business logic, user interactions, and functional specifications, aiding BAs in their analysis and documentation.  

#### 1.2.3 Project Managers (PMs)  
- Project managers use the SRS to understand the scope of the project, user needs, and constraints. They ensure that the project aligns with user expectations and oversee that the development process meets the specified requirements.  

#### 1.2.4 Developers  
- Developers refer to the SRS to understand required functionalities, user interactions, and constraints to guide the development process.  

#### 1.2.5 QA/QC Engineers  
- The SRS provides a basis for developing test cases and validating that the implemented system meets the specified quality standards.  

#### 1.2.6 Users (Buyers and Sellers)  
- Their interaction with the system primarily occurs through functional requirements that they will give to achieve better visualization of the system.  

#### 1.2.7 Testers  
- Testers utilize the SRS to create test scenarios and validate expected system behaviors. They ensure that the system meets the specified functional and non-functional requirements.  

By tailoring information to each group's specific needs, the SRS aims to foster a shared understanding among the diverse stakeholders involved in the development and utilization of the selling and buying system.  

### 1.3 Intended Use  
#### 1.3.1 Customers  
- Browse product listings and filter items by category, price, size, and brand.  
- View high-resolution images, videos, and product descriptions.  
- Add items to a cart and proceed to checkout.  
- Make secure payments using multiple payment options.  
- Leave product reviews and ratings.  

#### 1.3.2 Administrators  
- Manage product inventory, pricing, and stock levels.  
- Track customer orders and process refunds.  
- Handle customer queries and complaints.  

#### 1.3.3 Guest Users  
- Browse products without logging in.  
- View product details and pricing.  
- Sign up or log in for a personalized experience.  

### 1.4 Product Scope  
- Develop a scalable and user-friendly e-commerce platform for Elektra.  
- Provide a seamless online shopping experience with secure payment and order tracking.  
- Ensure high performance, security, and mobile responsiveness.  
- Fully functional e-commerce website.  
- User account management system.  
- Secure payment gateway integration.  
- Admin panel for inventory and order management.  

### 1.5 Risk Analysis  
- Budget limitations for development and marketing.  
- Strict timeline for website launch.  
- Compliance with industry regulations (data security, payment processing, etc.).  
- Dependence on third-party services for payment and shipping.  

---

## 2. Overall Description  

### 2.1 User Classes and Characteristics  
#### 2.1.1 Customers  
**Characteristics:**  
- Customers visit the website to browse different clothing items.  
- They use the search and filter options to find specific products.  
- Customers place orders, make payments, and track their deliveries.  
- They can create accounts to manage their personal details and order history.  
- Customers can leave reviews and ratings based on their shopping experience.  

#### 2.1.2 Vendors  
**Characteristics:**  
- Vendors list their clothing products on the platform with descriptions, images, and prices.  
- They update product availability and manage inventory.  
- Vendors handle customer orders and ensure timely delivery.  
- They respond to customer inquiries and communicate order updates.  

#### 2.1.3 Administrators  
**Characteristics:**  
- Administrators manage the overall platform and ensure smooth operation.  
- They approve vendor registrations and verify their business details.  
- Admins monitor customer feedback and maintain service quality.  
- They handle complaints, returns, and refunds.  
- Admins ensure security by monitoring transactions and preventing fraud.  

### 2.2 User Needs  
#### 2.2.1 Customers  
- Easy browsing of different categories.  
- Smooth ordering and checkout process.  
- Secure payments via multiple methods.  
- Personalized recommendations.  
- Accessible customer support.  

#### 2.2.2 Vendors  
- Simple dashboard for product management.  
- Sales tracking and performance insights.  
- Efficient order processing and notifications.  
- Direct communication with customers and administrators.  

#### 2.2.3 Administrators  
- Full control over user accounts.  
- Monitoring system performance.  
- Transaction oversight.  
- Review control and customer support coordination.  

### 2.3 Operating Environment  
**Hardware Requirements:**  
- Desktops/Laptops: Minimum Intel Core i3, 4GB RAM, 128GB storage.  
- Mobile Devices: Compatible with iOS (version 12 and above) and Android (version 9 and above).  

**Supported Operating Systems:**  
- Windows 10 and later.  
- macOS Catalina 10.15 and later.  
- Ubuntu 20.04 LTS and later.  
- iOS 12 and above, Android 9.0 and above.  

**Software and Applications:**  
- Web Browsers: Chrome, Firefox, Edge, Safari (latest versions).  
- Backend Technologies: Node.js/Python (Django/Flask).  
- Frontend Frameworks: React.js, Vue.js, or Angular.  
- Database: PostgreSQL, MySQL, or MongoDB.  
- Payment Integration: Bkash, Nagad, Rocket, Upay.  

**Network Requirements:**  
- Minimum Speed: 5 Mbps.  
- Cloud-based hosting (AWS, Google Cloud, or Azure).  

**Security Features:**  
- SSL/TLS encryption for transactions.  
- Multi-step authentication.  
- AI-based fraud detection.  
- GDPR and local data protection compliance.  

---

## 2. Requirements  

#### 3.1 Functional Requirements

##### 3.1.1 User Login
**As a user,** I want to log into my account using my credentials to access my profile and check my order history.

**Confirmation:**  
- User can log in by using their Email & password.

**Failure Conditions:**
- If the email/password is incorrect.

##### 3.1.2 Register New User
**As a user,** I want to create my account using my email & password so that I can make purchases and track my order and order history.

**Confirmation:**
- The user can register using a valid email.
- The password must be secure/strong.
- The user will receive a verification mail before activation.

**Failure Conditions:**
- Register fails if the email has been registered into another account.
- Register fails if the password is weak.

##### 3.1.3 Shop Item Management  
**As an admin,** I want to add, update, and delete items so that I can maintain the store’s inventory.

**Confirmation:**
- Admin can create new product listings with images and descriptions.
- The admin can update existing items’ prices, quantities, images, or descriptions.

**Failure Conditions:**
- Update fails if mandatory fields are missing.

##### 3.1.4 Search Items
**As a user,** I want to search items using keywords so that I can find my products on the fly.

**Confirmation:**
- Display search results based on the keyword.
- Users can filter results by category, popularity, and price.

**Failure Conditions:**
- No results are shown if there are no matching products.

##### 3.1.5 Browse Items
**As a shopper,** I want to browse the website without logging in so that I can see what the website has to offer.

**Confirmation:**
- The user can view products, prices & descriptions.
- Infinite scrolling is available for long pages.

**Failure Conditions:**
- Browsing fails if the server is down.

##### 3.1.6 Add to Cart
**As a user,** I want to add items to the cart so that I can purchase multiple items at once.

**Confirmation:**
- Users can add multiple items to the cart.

**Failure Conditions:**
- Items can’t be added to the cart if they are out of stock.

##### 3.1.7 Cart Management
**As a user (shopper),** I want to be able to edit or remove items in my shopping cart, so that I can update the cart if I change my mind.

**Acceptance Criteria:**  
- **Scenario: Remove item**  
  Since I have decided I no longer want to order a specific item, then I will click the remove item button in the cart.
- **Scenario: Add more of the same item**  
  When I want to order more than one of the same item, then I will click the plus icon on the item. The quantity of the item will increase.  

##### 3.1.8 Add Item Reviews
**As a user (shopper),** I want to leave reviews for products that I have purchased, so that others can see what I thought of it.

**Confirmation:**
- Customers can leave a text review along with a rating on products they ordered.

**Failure:**
- Review cannot be posted if the item was not ordered by the user.

##### 3.1.9 Checkout and Payment Processing
**As a user (shopper),** I want to check out all the products in my cart securely, so that I can be assured that I will receive my order.

**Confirmation:**
- The payment has been confirmed and the order has been placed to the correct address.

**Failure:**  
- The user’s payment could not be completed and the order could not be placed.

##### 3.1.10 Order Tracking
**As a user (shopper and admin),** I want to track the current location and progress of an order, so that I know when it will reach.

**Acceptance Criteria:**  
- **Scenario: Customer checking order progress**  
  I want to see where my parcel is now, also I would like to know how long it will take to arrive at my address.
- **Scenario: Admin wants to track orders**  
  I want to monitor the progress of all the active orders.

##### 3.1.11 Order Cancellation
**As a user (shopper),** I want to have the choice of canceling my order before it is shipped, so that I can get a refund if needed.

**Confirmation:**
- The order has been successfully canceled and a refund is issued in the amount of the order.

**Failure:**
- The order could not be canceled as it has already been shipped and is on the way or has already arrived.

##### 3.1.12 Customer Support
**As a user (shopper),** I want customer support from a representative, so that I can get help with any issues I face with purchases.

**Acceptance Criteria:**
- **Scenario:** I am facing some issues while trying to order an item, so I want assistance from someone either via live chat or through a call.

---

#### 3.2 Non-Functional Requirements

##### 3.2.1 Performance Requirements
- The website must load in under 3 seconds.
- System must support at least 300 users without any performance issues.

##### 3.2.2 Safety Requirements
- The system must backup data every 24 hours.
- User financial data must not be saved in the website's database.

##### 3.2.3 Security Requirements
- Website must use password protection and multi-factor authentication for all user accounts.
- Sensitive user data such as personal information and payment details must be encrypted for storage.

##### 3.2.4 Website Quality Requirements
- The user interface should be easy to use and understand for all users.
- The website should be responsive so it can function on all platforms.
- The codebase for the site should be modular and standardized for easy maintenance during future updates.

