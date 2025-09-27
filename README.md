
# E-shop-website-Academic

A simple e-commerce web application built with PHP. Features include product management, user authentication, shopping cart, order history, admin panel, and advanced search. Suitable for learning and small-scale online shop projects.

## Features

- User registration, login, and profile management
- Product listing, search (basic & advanced), and filtering
- Shopping cart and watchlist functionality
- Purchase and order history tracking
- Admin panel for managing products, users, and messages
- Invoice generation and status management
- Feedback and messaging system

## Folder Structure

```
├── addProduct.php, updateProduct.php, ...      # Product management scripts
├── cart.php, addToCartProcess.php, ...         # Cart and purchase logic
├── adminPanel.php, manageProduct.php, ...      # Admin features
├── userProfile.php, signInProcess.php, ...     # User features
├── resource/                                  # Images, icons, and assets
├── font/                                      # Font files
├── style.css, bootstrap.css, script.js         # Frontend assets
├── connection.php                             # Database connection
└── ...
```

## Setup Instructions

1. Clone the repository:
	```
	git clone https://github.com/rv0627/E-shop-website-Academic.git
	```
2. Place the project in your web server directory (e.g., `htdocs` for XAMPP).
3. Import the database (see `connection.php` for DB details).
4. Update database credentials in `connection.php` if needed.
5. Access the site via your local server (e.g., `http://localhost/eShop`).

## Usage

- Register as a new user or sign in as admin
- Browse, search, and filter products
- Add products to cart or watchlist
- Purchase products and view order history
- Admins can manage products, users, and view messages

## License

For academic and learning purposes only.
