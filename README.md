<div align="center">

# 🛍️ My First Project: Flutter E-commerce App

**A colorful shopping app UI built with Flutter and Provider, with category filters, product details, favorites, a working cart and order history.**

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.4-0175C2?logo=dart&logoColor=white)
![Provider](https://img.shields.io/badge/State-Provider-FF660E)
![Google Fonts](https://img.shields.io/badge/Font-Mulish-4285F4?logo=googlefonts&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS-3DDC84?logo=android&logoColor=white)

<img src="images/slider.jpg" alt="App banner" width="600" />

### 🚀 [Open the live demo](https://mdfarhadhossenimon.netlify.app/my-first-project/)

</div>

---

## 📌 About

This is my **first full Flutter project**: an e-commerce shopping app with a clean orange theme (`#FF660E`) and the **Mulish** font. All products are stored locally in Dart models, and **Provider** handles the cart and favorites state across screens.

## ✨ Features

### 🏠 Home
- Custom app bar and **search bar**
- **Image slider** banner ("Super Sale Discount")
- **Category chips**: All, Shoes, Beauty, Women's Fashion, Jewelry and Men's Fashion
- **Product grid** that filters by the selected category (30+ products)

### 📦 Product details
- Image slider for the product
- Title, price, rating and review count, seller name
- **Color options** and a description section
- **Add to cart** with a quantity counter

### ❤️ Favorites
- Tap the heart to add or remove a product
- Dedicated **Favorites** screen

### 🛒 Cart and checkout
- Increase / decrease quantity or remove items
- **Live total price** calculated by `CartProvider`
- Checkout panel with a **discount code** field

### 👤 Profile and orders
- **My Profile** screen
- **My Orders** list with status: Delivered, In Progress or Cancelled
- **Order details** page with a seller to receiver progress preview

### 🧭 Navigation
Bottom bar with a floating **Home** button: **Grid · Favorites · Home · Cart · Profile**

## 🛠️ Tech Stack

| Purpose | Package |
|---|---|
| State management | [`provider`](https://pub.dev/packages/provider) (`CartProvider`, `FavoriteProvider`) |
| Typography | [`google_fonts`](https://pub.dev/packages/google_fonts) (Mulish) |
| UI | Flutter Material widgets |

## 📂 Project Structure

```text
lib/
├── main.dart                 # MultiProvider + theme
├── constants.dart            # App colors
├── models/
│   ├── product_model.dart    # Product data (30+ items)
│   └── category.dart         # Categories
├── Provider/
│   ├── add_to_cart_provider.dart
│   └── favorite_provider.dart
└── screens/
    ├── nav_bar_screen.dart   # Bottom navigation
    ├── Home/                 # Home, app bar, search, slider, product card
    ├── Detail/               # Product details + add to cart
    ├── Favorite/             # Favorites list
    ├── Cart/                 # Cart + checkout
    ├── Grid view/            # Grid page
    └── Profile/              # Profile + My Orders + order details
images/                       # Product, category and banner images
```

## 🚀 Getting Started

```bash
# Clone
git clone https://github.com/MdFarhadHossenImon/my_first_project.git
cd my_first_project

# Install packages
flutter pub get

# Run
flutter run
```

**Requirements:** Flutter SDK with Dart `>=3.4.3`.

## 🗺️ Roadmap

- [ ] Connect to a real product API
- [ ] User login and saved carts
- [ ] Payment integration
- [ ] Live order tracking chart

## 👨‍💻 Author

**Md Farhad Hossen Imon**: [GitHub](https://github.com/MdFarhadHossenImon) · [LinkedIn](https://www.linkedin.com/in/md-farhad-hossen-imon-403a25259/)

<div align="center">

⭐ If you like this project, give it a star!

</div>
