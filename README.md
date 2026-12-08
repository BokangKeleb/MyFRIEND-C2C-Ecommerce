# MyFRIEND – C2C E-Commerce Platform

**An independently developed customer-to-customer e-commerce platform built to support South African informal traders and buyers.**

## Project Overview

MyFRIEND is a web-based customer-to-customer (C2C) e-commerce platform developed to provide informal traders with an opportunity to sell their products online.

The platform allows sellers to create their own shops, upload products and manage customer orders, while buyers can browse available products, make purchases and choose between delivery and collection options.

The project was independently developed as part of my Computer Science studies, providing practical experience in full-stack web development, database management, payment integration and application security.

**Project status:** Completed – runs locally using XAMPP.

## Features

### Buyer functionality
- User registration and login.
- Browse available products.
- Search and filter products by category and province.
- View product and seller information.
- Add products to a shopping cart.
- Complete checkout.
- Choose between available delivery and collection options.
- Pay online using PayFast Sandbox.
- Select cash on delivery or cash on collection where available.
- View order history and payment status.
- Submit complaints to the administrator.

### Seller functionality
- Create and manage a seller shop.
- Add shop contact information and location.
- Configure collection availability.
- Upload and manage products.
- Manage product listings.
- View incoming customer orders.
- Monitor payment statuses.
- Update orders as delivered or collected.

### Administrator functionality
- Access an administration dashboard.
- Manage registered users.
- Manage product listings.
- View transactions.
- Review and manage customer complaints.
- Remove users or products where necessary.

## Technologies Used

| Technology | Purpose |
|---|---|
| PHP | Server-side application logic |
| MySQL / MariaDB | Database management |
| HTML5 | Page structure |
| CSS3 | Styling and layouts |
| Bootstrap 5 | Responsive interface |
| JavaScript | Client-side functionality |
| PayFast Sandbox | Online payment testing |
| XAMPP | Local development environment |
| phpMyAdmin | Database administration |

## Payment Integration

MyFRIEND integrates PayFast Sandbox to simulate online payments during testing.

The payment process involves:
1. A buyer selects online payment during checkout.
2. The application redirects the buyer to PayFast Sandbox.
3. The buyer completes the simulated payment.
4. PayFast returns the payment response to the application.
5. The application processes the payment notification and updates the order status.

The platform also accommodates cash on delivery and cash on collection where available.

No real payment processing is currently active.

## Database

The application uses a relational MySQL/MariaDB database to manage information relating to users, products, shopping carts, transactions, complaints and password recovery.

The database supports the relationships between buyers, sellers, products and orders. The currently committed SQL dump still needs to be sanitised before it can be recommended for reuse: it contains inserted records and hosting-specific metadata. Use a clean schema-only export for local setup.

## Running the Project Locally

### Requirements
- XAMPP
- PHP
- MySQL or MariaDB
- A web browser

### Installation

1. Clone or download this repository.
2. Place the project folder inside the XAMPP `htdocs` directory.
3. Start Apache and MySQL through the XAMPP Control Panel.
4. Create a local MySQL database using phpMyAdmin.
5. Import a sanitised, schema-only SQL export into your local database. **Do not import the currently committed `database/database_schema.sql` until it has been replaced with a schema-only export**, because the existing file contains sample records and hosting-specific database metadata.
6. Configure the local database connection using the supplied example configuration.
7. Configure PayFast Sandbox credentials if you want to test the online payment functionality.
8. Open the application in your browser:

`http://localhost/MyFRIEND-C2C-Ecommerce/`

**Note:** Private credentials and database records should never be committed to the public repository.

## What I Learned

Developing MyFRIEND allowed me to gain practical experience in:

- Building a full-stack web application independently.
- Designing and working with relational databases.
- Implementing user authentication and session management.
- Developing buyer, seller and administrator functionality.
- Integrating a third-party payment gateway.
- Implementing shopping cart and checkout processes.
- Handling application data between the frontend and backend.
- Testing and troubleshooting application functionality.
- Understanding the importance of security in web applications.

## Future Improvements

Potential improvements include:
- Integrating a live payment gateway.
- Implementing automated delivery integrations.
- Improving the user interface and overall user experience.
- Expanding reporting and analytics functionality.
- Adding further security and performance improvements.

## Author

**Bokang Kelebonye**

BSc Computer Science

GitHub: [BokangKeleb](https://github.com/BokangKeleb)
