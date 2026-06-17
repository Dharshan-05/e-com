# 🐾 Animal Marketplace

> A full-featured pet adoption & sales platform — connect verified sellers with loving pet owners.

![HTML](https://img.shields.io/badge/HTML-80.6%25-E34F26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-17.0%25-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![CSS](https://img.shields.io/badge/CSS-2.4%25-1572B6?style=flat-square&logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=flat-square&logo=bootstrap&logoColor=white)

---

## 📖 About

**Animal Marketplace** is a modern e-commerce web application designed for buying, selling, and adopting pets. It provides a seamless experience for both buyers and sellers with features like a browsable marketplace, shopping cart, watchlist, and user profiles — all powered by vanilla JavaScript and localStorage for persistence.

---

## ✨ Features

- 🏪 **Marketplace** — Browse animals by category, price range, location, and more
- 🔍 **Search & Filter** — Smart filtering with sort options (newest, price, popularity)
- 🛒 **Shopping Cart** — Add animals to cart and proceed to checkout
- ❤️ **Watchlist** — Save favourite listings to revisit later
- 👤 **User Profiles** — View and manage your account details
- 📦 **Sell Listings** — List your own animals for sale
- 🐾 **Animal Detail Pages** — Rich detail view for each listing
- 📱 **Responsive Design** — Fully mobile-friendly with a dedicated responsive stylesheet

---

## 🗂️ Project Structure

```
e-com/
├── index.html          # Landing page / home
├── marketplace.html    # Browse all animal listings
├── animal-detail.html  # Single animal detail view
├── cart.html           # Shopping cart
├── checkout.html       # Checkout flow
├── sell.html           # Create a new listing
├── watchlist.html      # Saved / favourited listings
├── profile.html        # User profile page
├── app.js              # Main application controller (AnimalMarketplace class)
├── profile.js          # Profile page logic
├── responsive.css      # Mobile-responsive styles
└── .vscode/            # VS Code workspace settings
```

---

## 🚀 Getting Started

No build step required — this is a pure HTML/CSS/JS project.

### Option 1 — Open directly in browser

```bash
# Clone the repository
git clone https://github.com/Dharshan-05/e-com.git

# Open the project
cd e-com
start index.html      # Windows
open index.html       # macOS
xdg-open index.html   # Linux
```

### Option 2 — Use Live Server (recommended for development)

1. Install the **Live Server** extension in VS Code
2. Right-click `index.html` → **Open with Live Server**
3. The app will open at `http://127.0.0.1:5500`

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure & semantics |
| CSS3 / Vanilla CSS | Styling & animations |
| JavaScript (ES6+) | App logic, state management |
| Bootstrap 5.3 | Responsive grid & UI components |
| Font Awesome 6 | Icons |
| Google Fonts (Poppins, Montserrat) | Typography |
| localStorage | Client-side data persistence |

---

## 💡 How It Works

The app is driven by a single `AnimalMarketplace` class in `app.js` that manages global state:

- **Animals, users, cart, watchlist, and orders** are stored in `localStorage` and loaded on startup.
- On first launch, sample animal and user data is auto-generated.
- Filters and search update the marketplace view in real-time.
- All page-to-page navigation preserves state via localStorage.

---

## 📸 Pages Overview

| Page | Description |
|---|---|
| `index.html` | Hero landing page with featured listings |
| `marketplace.html` | Full searchable & filterable animal catalogue |
| `animal-detail.html` | Individual animal listing with photos & seller info |
| `cart.html` | Review selected animals before purchase |
| `checkout.html` | Complete the purchase flow |
| `sell.html` | Form to create a new animal listing |
| `watchlist.html` | Saved listings for logged-in user |
| `profile.html` | User account & listings management |

---

## 🤝 Contributing

Contributions are welcome! To get started:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📄 License

This project is open source. Feel free to use, modify, and distribute it.

---

## 👤 Author

**Dharshan-05**  
GitHub: [@Dharshan-05](https://github.com/Dharshan-05)
