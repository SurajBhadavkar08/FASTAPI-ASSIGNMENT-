# FastAPI — Day 1 Practice Tasks

This project is the solution to the **Day 1 Practice Tasks** for the FastAPI Internship Training. The assignment focuses on building simple RESTful API endpoints using FastAPI for an e-commerce store context.

## 🚀 Project Overview

The project simulates an e-commerce backend API built entirely in Python using **FastAPI**. It includes operations to manage a list of products, view store statistics, search for items by name, filter by category, and even find the best deals!

### 📖 Detailed Project Explanation

This assignment serves as a hands-on introduction to building RESTful APIs using the FastAPI framework. The core objective is to understand how to handle HTTP GET requests, route parameters, and manipulate data structures (like Python lists and dictionaries) to return JSON responses.

**Key Technical Concepts Demonstrated:**
- **Routing:** Defining various URL paths (`/products`, `/store/summary`, etc.) to trigger specific Python functions.
- **Path Parameters:** Extracting variables directly from the URL (e.g., `{category_name}`, `{keyword}`) to dynamically filter data.
- **List Comprehensions:** Using Python's concise syntax to filter the product list based on specific conditions (e.g., matching category strings, checking an `in_stock` boolean flag, or performing substring searches).
- **Data Aggregation:** Calculating totals, counting specific items (in-stock vs. out-of-stock), and finding minimum/maximum values within a dataset.
- **Error Handling:** Returning meaningful dictionary responses (e.g., `{"error": "No products matched your search"}`) when a filter yields no results.

**The "Database":**
For simplicity in this Day 1 exercise, the data is not stored in a real database (like PostgreSQL or MongoDB) but is instead represented statically as a list of Python dictionaries (`products = [{...}, {...}]`). In a real-world scenario, this list would be replaced by database queries.

### 📁 Project Structure (as required by instructions):
```text
YOUR_UNIQUE_INTERNID_FASTAPI
└── ASSIGNMENT 1
    ├── main.py              # The primary FastAPI code (Server)
    ├── README.md            # Project documentation (This file)
    ├── Q1_Output.png        # Screenshot of Task 1 Output
    ├── Q2_Output.png        # Screenshot of Task 2 Output 
    ├── Q3_Output.png        # Screenshot of Task 3 Output
    ├── Q4_Output.png        # Screenshot of Task 4 Output
    ├── Q5_Output.png        # Screenshot of Task 5 Output
    └── Bonus_Output.png     # Screenshot of Bonus Output
```
*(Make sure to add your screenshots in the folder before submission).*

---

## 🛠️ Requirements & Installation

1. Make sure Python is installed on your machine.
2. Install the necessary packages via the command line:

```bash
python -m pip install fastapi uvicorn
```

---

## 💻 How to Run the Project

To start the local development server, open your terminal, navigate to the **`ASSIGNMENT 1`** folder, and run:

```bash
python -m uvicorn main:app --reload
```

Once running, you can interact with your API by visiting the automatic interactive API documentation interface (Swagger UI):
👉 **[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)**

*(Note: The root default page `http://127.0.0.1:8000/` will show "404 Not Found" because we haven't defined a base endpoint, which is normal for this assignment).*

---

## 🎯 Completed Endpoints (Assignment Tasks)

Here are the endpoints created to solve each of the assignment questions:

### 1️⃣ Add 3 More Products (Q1)
- **Endpoint:** `GET /products`
- **Goal:** View the list of all products, verifying that the 3 new products (Laptop Stand, Mechanical Keyboard, Webcam) have been added, making the total count 7.
- **Link:** [http://127.0.0.1:8000/products](http://127.0.0.1:8000/products)

### 2️⃣ Category Filter Endpoint (Q2)
- **Endpoint:** `GET /products/category/{category_name}`
- **Goal:** Filter products dynamically by category (e.g., Electronics, Stationery). It's case-insensitive! 
- **Links to Test:**
  - [http://127.0.0.1:8000/products/category/Electronics](http://127.0.0.1:8000/products/category/Electronics)
  - [http://127.0.0.1:8000/products/category/Stationery](http://127.0.0.1:8000/products/category/Stationery)

### 3️⃣ Show Only In-Stock Products (Q3)
- **Endpoint:** `GET /products/instock`
- **Goal:** Shows only the products that are currently in stock alongside the exact count of them.
- **Link:** [http://127.0.0.1:8000/products/instock](http://127.0.0.1:8000/products/instock)

### 4️⃣ Build a Store Info Endpoint (Q4)
- **Endpoint:** `GET /store/summary`
- **Goal:** Retrieves a high-level summary of store statistics, including the store name, total products, in-stock/out-of-stock counts, and available categories.
- **Link:** [http://127.0.0.1:8000/store/summary](http://127.0.0.1:8000/store/summary)

### 5️⃣ Search Products by Name (Q5)
- **Endpoint:** `GET /products/search/{keyword}`
- **Goal:** Perform a case-insensitive search for a specific product by a portion of its name.
- **Links to Test:**
  - [http://127.0.0.1:8000/products/search/mouse](http://127.0.0.1:8000/products/search/mouse)
  - [http://127.0.0.1:8000/products/search/BOOK](http://127.0.0.1:8000/products/search/BOOK)

### ⭐ Cheapest & Most Expensive Product (Bonus)
- **Endpoint:** `GET /products/deals`
- **Goal:** Finds and returns the product with the highest price as "premium_pick" and the product with the lowest price as "best_deal".
- **Link:** [http://127.0.0.1:8000/products/deals](http://127.0.0.1:8000/products/deals)
