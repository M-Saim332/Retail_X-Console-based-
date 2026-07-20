# 🛍️ Retail-X — AI Integrated Retail Engine

**Retail-X** (aka *The Stock Engine*) is a console-based clothing inventory management system built in Python, developed as a first-semester final project at the **University of Engineering & Technology, Lahore**. It combines classic CRUD-style inventory management with an AI-powered shopping/styling assistant, **StyleBot**, built on Google's **Gemini API**.

---

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Usage](#-usage)
- [Security Note](#-security-note)
- [License](#-license)

---

## ✨ Features

### 🛡️ Admin Access (password-protected)
- ➕ **Add Item** — add new clothing items with ID, name, category, size, color, quantity, and price
- 📋 **View Items** — list full inventory with color-coded stock levels
- 🔍 **Search Item** — search by Product ID or Name
- 📂 **Filter by Category** — view items grouped by category
- 🔄 **Update Item** — edit any field of an existing product
- 🗑️ **Delete Item** — remove a product (with confirmation prompt)
- ⚠️ **Low Stock Alerts** — flags items with quantity below 20
- 📈 **Sales Report** — view full sales history and total revenue
- 🤖 **StyleBot** — AI fashion & inventory assistant

### 👤 User Access
- 📋 View available products
- 🔍 Search products by ID or name
- 📂 Filter products by category
- 💳 Buy products (updates inventory & logs the sale)
- 🤖 Chat with StyleBot for styling/shopping help

### 🤖 StyleBot (Gemini-powered assistant)
- Provides occasion-based outfit suggestions (casual, business, party, seasonal)
- Explains fabric care, sizing, and fit guidance
- Guides users through store/inventory navigation
- Scoped system prompt keeps it focused on fashion & store topics only (no medical, financial, or legal advice)

### 🎨 Terminal Experience
- Full-color terminal UI using `colorama`
- ASCII-art banner and themed menus
- Color-coded stock-level indicators (red/yellow/green by quantity)

---

## 🛠 Tech Stack

| Component | Technology |
|---|---|
| Language | Python 3 |
| AI Assistant | Google Gemini API (`google-genai`, model `gemini-2.5-flash`) |
| Terminal Styling | `colorama` |
| Data Storage | JSON files (`inventory.json`, `sales_history.json`) |

---

## 📁 Project Structure

```
Retail_X-Console-based-/
├── retailx.py                  # Main application (menus, inventory logic, StyleBot chat)
├── inventory.json              # Persisted product inventory
├── sales_history.json          # Logged sales transactions
└── tempCodeRunnerFile.python   # Leftover temp file from an IDE code runner
```

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- A Google Gemini API key ([Google AI Studio](https://aistudio.google.com/))

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/M-Saim332/Retail_X-Console-based-.git
   cd Retail_X-Console-based-
   ```
2. Install dependencies:
   ```bash
   pip install google-genai colorama
   ```
3. Set your Gemini API key as an environment variable (see [Security Note](#-security-note) below) and update `retailx.py` to read it from the environment instead of a hardcoded string.
4. Run the app:
   ```bash
   python retailx.py
   ```

---

## 🕹️ Usage

On launch, choose from the main menu:

| Option | Role |
|---|---|
| `1` | 🛡️ Admin Access (password required) |
| `2` | 👤 User Access |
| `3` | 🚪 Exit |

**Default admin password:** `admin123`

> ⚠️ Change this default password before any real deployment.

---

## 🔒 Security Note

The current codebase has the Gemini API key hardcoded directly in `retailx.py`. Before pushing further changes or sharing the repo:

- **Revoke/rotate** the exposed key in Google AI Studio.
- Load the key from an environment variable instead, e.g.:
  ```python
  import os
  client = genai.Client(api_key=os.environ["GEMINI_API_KEY"])
  ```
- Set the variable in your shell (or a `.env` file excluded via `.gitignore`):
  ```bash
  export GEMINI_API_KEY="your-key-here"
  ```

---

## 📄 License

This project was built as a first-semester academic project. No license has been specified in the repository — check with the repo owner ([M-Saim332](https://github.com/M-Saim332)) before reuse.
