# 📱 MobiZone — Mobile Accessories Catalog

A full-featured, mobile-first product catalog for mobile accessories businesses. Built with React + Vite + Firebase, inspired by Meesho/IndiaMART-style catalogs.

---

## ✨ Features

| Feature | Details |
|---|---|
| 🛍️ Product Catalog | Grid layout, category filters, search, sorting |
| 💬 WhatsApp Inquiry | One-tap WhatsApp button pre-fills product name + price |
| 🔐 Admin Login | Firebase Auth (email/password) |
| ➕ Add Products | Name, price, original price, category, badge, description, stock status |
| 🖼️ Image Upload | Firebase Storage with upload progress bar |
| ✏️ Edit / Delete | In-place editing, confirmation dialog on delete |
| 📦 Categories | Cases, Chargers, Cables, Earphones, Power Banks, Screen Guards, Wireless & more |
| 📱 Mobile-First | Responsive 2→5 column grid, sticky header + filters, bottom-sheet modals |
| 🔢 Real-time DB | Firestore live updates — no page refresh needed |
| 💀 Skeleton Loading | Shimmer cards while products load |

---

## 📁 Folder Structure

```
mobile-catalog/
├── index.html
├── vite.config.js
├── package.json
├── README.md
│
└── src/
    ├── main.jsx                   # Entry point
    ├── App.jsx                    # Router + Providers
    ├── firebase.js                # Firebase init ← PUT YOUR CONFIG HERE
    │
    ├── styles/
    │   └── globals.css            # CSS variables, resets, utilities
    │
    ├── context/
    │   ├── AuthContext.jsx        # useAuth() — login, logout, user state
    │   └── ProductsContext.jsx    # useProducts() — CRUD + real-time sync
    │
    ├── utils/
    │   ├── constants.js           # Categories, WhatsApp number, brand info
    │   └── storage.js             # uploadImage, deleteImage, validateImage
    │
    ├── pages/
    │   ├── HomePage.jsx           # Public catalog page
    │   ├── HomePage.css
    │   ├── AdminLoginPage.jsx     # Admin sign-in
    │   ├── AdminLoginPage.css
    │   ├── AdminPage.jsx          # Protected admin dashboard
    │   └── AdminPage.css
    │
    └── components/
        ├── common/
        │   ├── Header.jsx         # Sticky header with search + nav
        │   ├── Header.css
        │   ├── ProtectedRoute.jsx # Auth guard for /admin
        │   └── ConfirmDialog.jsx  # Delete confirmation modal
        │   └── ConfirmDialog.css
        │
        ├── catalog/
        │   ├── ProductCard.jsx    # Individual product card + WhatsApp CTA
        │   ├── ProductCard.css
        │   ├── ProductGrid.jsx    # Responsive grid + skeleton states
        │   ├── ProductGrid.css
        │   ├── CategoryBar.jsx    # Horizontal scrollable category chips
        │   ├── CategoryBar.css
        │   ├── SortBar.jsx        # Product count + sort dropdown
        │   └── SortBar.css
        │
        └── admin/
            ├── ProductForm.jsx    # Add/Edit modal with image upload
            ├── ProductForm.css
            ├── AdminProductRow.jsx # Admin list item with edit/delete
            └── AdminProductRow.css
```

---

## 🚀 Setup Guide

### 1. Create a Firebase Project

1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Click **Add project** → name it (e.g. `mobizone-catalog`)
3. Disable Google Analytics (optional) → **Create project**

### 2. Enable Firebase Services

**Firestore Database:**
- Left menu → **Firestore Database** → **Create database**
- Choose **Start in test mode** (you can add security rules later)
- Select a region → **Enable**

**Firebase Storage:**
- Left menu → **Storage** → **Get started**
- Choose **Start in test mode** → **Done**

**Authentication:**
- Left menu → **Authentication** → **Get started**
- Click **Email/Password** → Enable → **Save**
- Go to **Users** tab → **Add user**
- Enter your admin email + password → **Add user**

### 3. Get Your Firebase Config

- Left menu → ⚙️ **Project Settings** → **General** tab
- Scroll to **Your apps** → click **</>** (Web)
- Register app → copy the `firebaseConfig` object

### 4. Add Config to the Project

Open `src/firebase.js` and replace the placeholder values:

```js
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project-id",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

### 5. Set Your WhatsApp Number

Open `src/utils/constants.js`:

```js
// Your WhatsApp business number with country code (no + sign)
export const WHATSAPP_NUMBER = '919876543210'; // e.g. India: 91 + 10-digit number

export const BUSINESS_NAME = 'MobiZone';       // Change to your shop name
export const BUSINESS_TAGLINE = 'Premium Mobile Accessories';
```

### 6. Install & Run

```bash
npm install
npm run dev
```

Visit `http://localhost:5173`

---

## 🔒 Firebase Security Rules (Production)

After testing, update your Firestore rules:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Anyone can read products
    match /products/{productId} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```

Storage rules:
```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /products/{allPaths=**} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```

---

## 🎨 Customization

| What to change | Where |
|---|---|
| Brand name, tagline | `src/utils/constants.js` |
| WhatsApp number | `src/utils/constants.js` |
| Product categories | `src/utils/constants.js` → `CATEGORIES` array |
| Color scheme | `src/styles/globals.css` → `:root` CSS variables |
| Hero banner text | `src/pages/HomePage.jsx` |
| Logo icon | `src/components/common/Header.jsx` |

---

## 📦 Build for Production

```bash
npm run build
# Output in /dist — deploy to Vercel, Netlify, Firebase Hosting, etc.
```

**Deploy to Firebase Hosting:**
```bash
npm install -g firebase-tools
firebase login
firebase init hosting    # point to dist/
npm run build
firebase deploy
```

---

## 🛠️ Tech Stack

- **React 18** + **Vite 5** — fast dev + build
- **React Router v6** — client-side routing
- **Firebase Firestore** — real-time NoSQL database
- **Firebase Storage** — image hosting
- **Firebase Auth** — admin authentication
- **Lucide React** — icon library
- **React Hot Toast** — notifications
- **CSS Variables** — theming without Tailwind overhead
