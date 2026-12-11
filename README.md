<div align="center">

# ☕ The Slow Pour

### Artisanal Coffee & Calm Spaces in India

*Unrushed mornings, poured by hand.*

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Dependencies](https://img.shields.io/badge/Dependencies-0-3F5237?style=for-the-badge)
![Responsive](https://img.shields.io/badge/Responsive-Yes-C59B6D?style=for-the-badge)
![Single File](https://img.shields.io/badge/Single%20File-index.html-281B15?style=for-the-badge)

<img src="slowpour-hero.jpg" alt="The Slow Pour home page" width="100%" />

A single-file, zero-dependency café website with a **20-item interactive menu**, **live cart**, **drink customizer**, **promo codes**, **pickup checkout** and **keyboard shortcuts**, built with pure HTML, CSS and vanilla JavaScript.

[🖼 Preview](#-preview) · [✨ Features](#-features-in-detail) · [🚀 Quick Start](#-quick-start) · [⌨️ Shortcuts](#️-keyboard-shortcuts) · [🧠 How It Works](#-how-it-works) · [🛠 Customize](#-customization)

</div>

---

## 📖 About

**The Slow Pour** is a front-end website concept for a fictional specialty coffee roastery with three cafés across India: **Dehradun**, **Bengaluru** and **Mumbai**. The whole site lives in one `index.html` file: no frameworks, no build step, no npm.

It has a warm cream-and-espresso design, glassmorphism navigation, animated ambient background blobs, and a complete ordering flow, from browsing the menu to generating a pickup token.

---

## 🖼 Preview

<div align="center">

| 🏠 Home & Brew Guide | 🍽 Menu (20 Signatures) |
|:---:|:---:|
| <img src="slowpour-brew-branch.jpg" alt="Hero with brew stages and branch switcher" width="100%" /> | <img src="slowpour-menu.jpg" alt="Menu grid with filters" width="100%" /> |

| ⚙️ Drink Customizer | 🛒 Cart, Promo & GST |
|:---:|:---:|
| <img src="slowpour-customizer.jpg" alt="Customizer modal" width="100%" /> | <img src="slowpour-cart.jpg" alt="Cart drawer" width="100%" /> |

| 🧾 Pickup Checkout | 🙋 Help Center |
|:---:|:---:|
| <img src="slowpour-checkout.jpg" alt="Checkout modal" width="100%" /> | <img src="slowpour-faq.jpg" alt="FAQ accordion and support form" width="100%" /> |

### 📱 Mobile Responsive

<img src="slowpour-mobile.jpg" alt="Mobile layout" width="260" />

</div>

> 📝 Screenshots were captured offline, so the menu cards show their built-in **emoji fallback** instead of the Unsplash photos. With an internet connection the real food photos load.

---

## ✨ Features in Detail

### 1️⃣ Animated Hero & Branch Switcher
- Shimmering gradient headline, steam particles, a pour stream and a bobbing cup
- **3-stage brew guide** (Bloom → Spiral Pour → Drawdown) that updates the title and description
- **Branch switcher** (Dehradun / Bengaluru / Mumbai) that syncs the cart, checkout and support form

<div align="center">
<img src="slowpour-brew-branch.jpg" alt="Brew stage 2 and Bengaluru selected" width="85%" />
</div>

---

### 2️⃣ Category Filters
Filter the 20 signatures by **Pour-Over & Brew**, **Signature Lattes**, **Teas & Matcha** or **Bakes & Savory**.

<div align="center">
<img src="slowpour-category.jpg" alt="Signature Lattes category" width="85%" />
</div>

---

### 3️⃣ Live Search
Search across names, descriptions and categories as you type. Press `/` to jump to the search box. If nothing matches, a friendly empty state suggests terms to try.

<div align="center">
<img src="slowpour-search.jpg" alt="Search results for matcha" width="85%" />
</div>

---

### 4️⃣ Drink Customizer
Tap ⚙ on any item to choose **milk** (Whole, Oat +₹45, Almond +₹40, Soy +₹30), **temperature** (Hot, Iced Block, Less Ice) and **sweetness** (Regular, 50%, Unsweetened). Identical customizations merge into one cart line.

<div align="center">
<img src="slowpour-customizer.jpg" alt="Customizer modal" width="60%" />
</div>

---

### 5️⃣ Smart Cart
Quantity controls, an automatic remove at 0, promo code **`SLOWPOUR10`** for 10% off, and **GST (5%)** calculated on the discounted subtotal. The cart survives page reloads via `localStorage`.

<div align="center">
<img src="slowpour-cart.jpg" alt="Cart with promo applied" width="85%" />
</div>

---

### 6️⃣ Pickup Checkout
Enter a name and phone, pick a **pickup timing** (ASAP / 30 min / 1 hr / Dine-in) and a **payment method** (UPI / Card / Cash). On submit the site generates a token like `SLP-4821`.

<div align="center">
<img src="slowpour-checkout.jpg" alt="Checkout modal" width="85%" />
</div>

---

### 7️⃣ Keyboard Shortcuts & Toasts
Press `1`–`9` / `0` to add drinks instantly, and a toast confirms each add.

<div align="center">
<img src="slowpour-hotkey.jpg" alt="Hotkey add with toast" width="85%" />
</div>

---

### 8️⃣ Help Center
An accordion FAQ and a **Barista Direct Line** form with a branch selector.

<div align="center">
<img src="slowpour-faq.jpg" alt="FAQ accordion" width="85%" />
</div>

---

### 🎨 Design System
- **Editorial typography:** *Fraunces* (serif display) with *Plus Jakarta Sans* via Google Fonts
- **Glassmorphism sticky navbar** with backdrop blur
- **Ambient background:** three drifting blurred color blobs
- **Scroll progress bar** with a gradient at the top of the page
- **Spring-easing micro-interactions** on cards, buttons and modals
- **Design tokens** as CSS variables (`--bg-cream`, `--gold-accent`, `--espresso` and more)
- **Responsive** layout with a mobile breakpoint at 900px

### ☕ Menu at a Glance

| Category | Items |
|---|---|
| **Pour-Over & Brew** | Ratnagiri Estate V60, Araku Valley Kalita Wave, 18-Hour Slow Cold Brew, Kyoto Drip Ice Tower, AeroPress Crisp Black |
| **Signature Lattes** | Cardamom Jaggery Latte, Sea Salt Oat Cortado, Rose & Pistachio Cloud, Toasted Ceylon Flat White, Orange Blossom Tonic Espresso |
| **Teas & Matcha** | Uji Ceremonial Matcha Latte, Iced Yuzu Matcha Spritz, Kangra First Flush Tea, Masala Chai Slow Simmer, Hibiscus Chamomile Cooler |
| **Bakes & Savory** | Brown Butter Croissant, Roasted Garlic Sourdough Toast, Almond Frangipane Danish, Spiced Banana Walnut Loaf, Ricotta & Fig Brioche Tartine |

### 📍 Our Three Spaces

| City | Location | Hours |
|---|---|---|
| 🏔️ Dehradun | Rajpur Road | 7:30 AM – 9:30 PM |
| 🌿 Bengaluru | Indiranagar | 7:00 AM – 10:30 PM |
| 🌊 Mumbai | Bandra West | 8:00 AM – 11:00 PM |

---

## 🚀 Quick Start

No installation needed.

```bash
# 1. Clone the repository
git clone https://github.com/Rishukumarsahu01/THE-SLOW-POUR.git

# 2. Enter the folder
cd THE-SLOW-POUR

# 3. Open it in your browser
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

Or use **VS Code → Live Server** for auto-reload while editing.

### 🌐 Deploy free on GitHub Pages
1. Go to **Settings → Pages**
2. Under **Source**, choose `Deploy from a branch`
3. Select `main` and `/ (root)`, then **Save**
4. Your site will be live at `https://Rishukumarsahu01.github.io/THE-SLOW-POUR/`

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|:---:|---|
| `1` – `9` | Add signatures #1–#9 to the cart |
| `0` | Add signature #10 to the cart |
| `/` | Focus the menu search box |
| `C` | Open or close the cart |
| `?` | Jump to the Help Center |
| `Esc` | Close the cart and any open modal |

> Shortcuts are disabled while you are typing in an input, textarea or select.

---

## 🧠 How It Works

```mermaid
flowchart LR
    A[Browse Menu] --> B{Add to cart}
    B -->|Quick add| C[Cart]
    B -->|Customize ⚙| D[Customizer Modal] --> C
    C --> E[Promo + GST]
    E --> F[Checkout Form]
    F --> G[Token generated 🎟]
    C -.->|saved| H[(localStorage)]
```

### Price calculation

```text
subtotal = Σ (unit price × quantity)
discount = 10% of subtotal (only if SLOWPOUR10 applied)
GST      = 5% of (subtotal − discount)
total    = subtotal − discount + GST
```

### State & persistence
A single `state` object holds the category, search text, selected branch, cart, promo status, active customizer item and payment method. The cart and branch are saved in `localStorage` (`slow_pour_cart`, `slow_pour_branch`) inside `try/catch`, so the site keeps working even if storage is blocked.

---

## 📂 Project Structure

```text
.
├── index.html     # Markup, CSS (design tokens) and JavaScript, all in one file
├── slowpour-*.jpg # Screenshots used in this README
└── README.md
```

Inside `index.html`:

| Part | Purpose |
|---|---|
| `:root` CSS variables | Colors, shadows, radii and easing curve (design tokens) |
| `MENU_ITEMS` array | All 20 menu items with name, category, price, tag, emoji, image and description |
| `BREW_STAGES` array | The three brew steps shown in the hero card |
| `state` object | Central app state |
| `renderMenu()` / `renderCart()` | Re-render the UI from state |
| `calculateTotals()` | Subtotal, discount, GST and total |

---

## 🛠 Customization

**Add a menu item:** append an object to `MENU_ITEMS`:

```js
{
  id: 21,
  name: "Your Drink",
  cat: "Signature Lattes",   // must match an existing category
  price: 280,
  tag: "New",
  emoji: "☕",
  img: "https://your-image-url.jpg",
  desc: "A short, tasty description."
}
```

If you add a new category, also add a matching button in `#categoryTabs`.

**Change the theme:** edit the colors in `:root`:

```css
--bg-cream: #FAF6F0;
--gold-accent: #C59B6D;
--espresso: #281B15;
```

**Change the promo code:** search for `SLOWPOUR10` in the script and update the check and discount rate.

---

## ⚠️ Notes & Limitations

- This is a **front-end demo**. Orders, payments and the support form are **simulated** and nothing is sent to a server.
- Images load from **Unsplash** and fonts from **Google Fonts**, so an internet connection is needed for them. Menu cards fall back to emojis if an image fails.
- The café names, addresses and phone numbers are **fictional**.

## 🗺 Roadmap

- [ ] Backend and database for real orders
- [ ] Real payment gateway integration (UPI / cards)
- [ ] Order tracking page
- [ ] Dark mode
- [ ] Accessibility audit (focus traps in modals, ARIA improvements)
- [ ] Whole-bean shop section

---

## 👤 Author

**Rishu Kumar Sahu**
B.Tech CSE student · Web development & AI enthusiast

- GitHub: [@Rishukumarsahu01](https://github.com/Rishukumarsahu01)
- LinkedIn: [rishu-kumar01](https://www.linkedin.com/in/rishu-kumar01)

---

<div align="center">

**Made with ☕ and a lot of patience.**

If you like this project, give it a ⭐

</div>
