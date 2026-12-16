# KryonBD — Electronics Storefront

KryonBD is a responsive, interactive electronics store inspired by premium tech retail experiences. It presents a flagship product catalog with a modern storefront, detailed product pages, shopping tools, checkout, account history, and a hidden management console.

The project is primarily a front-end demo built as a single-page website. Customer and admin data are stored in the browser with `localStorage`, so it can run without a database or server setup.

## What the Website Offers

### Product Discovery

- Browse a catalog of more than 80 electronics products across:
  - Smartphones
  - Laptops and tablets
  - Audio devices
  - Wearables
  - Gaming gear
  - Cameras
  - Accessories
- Filter products by category or brand.
- Sort and refine products by price and other shop controls.
- Search products by name, brand, or category through a liquid-glass search overlay.
- Open quick category and flash-deal flyouts for faster browsing.

### Product Details

- View product descriptions, ratings, stock, specifications, and original/discounted prices.
- Choose available colors or finishes.
- Choose available storage or configuration options.
- Compare selected devices in a side-by-side comparison view.
- Save devices to a wishlist.
- Add devices to the shopping bag with the selected finish and configuration.

### Shopping Bag and Checkout

- Review bag items, quantities, finishes, and configurations.
- Update item quantities or remove products.
- Apply percentage or flat-value promo codes.
- Choose delivery inside or outside Dhaka.
- See an itemized subtotal, discount, shipping cost, and final total.
- Enter customer name, Bangladesh mobile number, email, and delivery address.
- Choose a payment method:
  - Cash on Delivery
  - bKash
  - Nagad
  - Card / SSLCommerz

> The payment options are included as a storefront demo. They do not process live payments until connected to real payment gateways.

### Account and Order Tracking

- View saved wishlist items.
- View orders created through checkout.
- Review order IDs, totals, dates, payment methods, and current status.
- Track status changes between Processing, Confirmed, Shipped, Delivered, and Cancelled.

### Store Experience

- Responsive desktop and mobile layouts.
- Automatic day/night appearance with manual theme controls.
- Animated navigation, product cards, badges, banners, and page transitions.
- Mobile navigation dock.
- Customer reviews and trust information.
- Free-shipping, return, secure-payment, and support messaging.

## Hidden Admin Console

KryonBD includes a private `/admin` portal for store management. It is not linked from the public storefront navigation.

The admin console provides:

- Order overview and recorded revenue.
- Order status management.
- Active catalog and low-stock summaries.
- Product search, price, original-price, and inventory editing.
- Publishing of custom products.
- Percentage or flat-value promo code creation.
- Promo activation, pausing, and deletion.
- Admin ID and password setup or updates.
- A sign-in and sign-out flow.

Admin credentials are SHA-256 hashed and stored in the browser. This protects casual demo access but is **not** a production authentication system: it has no secure server session, role-based authorization, or multi-user identity provider.

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Browser `localStorage`
- SHA-256 Web Crypto API for demo admin credential hashing
- Vercel static-host configuration

No framework or external build process is required.

## Project Structure

```text
.
├── index.html       # Main interactive storefront
├── vercel.json      # Vercel routing, caching, and security headers
├── README.md        # Project documentation
├── web_images/      # Storefront product and website images
└── standalone/
    └── index.html   # Standalone copy of the website
```

## Run Locally

### VS Code and Live Server

1. Open the project folder in VS Code.
2. Install the **Live Server** extension by Ritwick Dey.
3. Right-click `index.html` and choose **Open with Live Server**, or click **Go Live**.
4. Open the displayed local URL in a browser.

The main storefront can also be opened directly from `index.html`, though a local web server is recommended for consistent routing and browser behavior.

### Admin Portal

- Local: `http://127.0.0.1:5500/#/admin` or `http://127.0.0.1:5500/admin`
- Vercel: `https://your-site.vercel.app/admin`

On the first admin visit, create an Admin ID and password. Use the Admin ID & Password tab to change credentials later.

## Deploy to Vercel

### From GitHub

1. Push or update this repository on GitHub.
2. Import the repository in Vercel.
3. Leave the framework preset as **Other**.
4. Deploy the project.

### From the Vercel CLI

```bash
npx vercel --prod
```

The `/admin` route is handled by `vercel.json` and serves the main single-page application.

## Data and Persistence

This version stores demo state in browser `localStorage` under KryonBD-specific keys, including:

- Shopping bag
- Wishlist
- Product comparison selections
- Customer orders
- Store promos
- Product overrides and custom products
- Admin account and session state
- Theme preference

Data is specific to the current browser and origin. Clearing browser storage removes the saved demo state, and changes do not automatically synchronize between devices or users.

## Production Limitations

Before using this project as a live e-commerce store, connect it to a backend and add:

- Real user authentication and server-side authorization
- A database or commerce CMS
- Inventory and order persistence
- Secure live payment gateway integration
- Order confirmation and delivery notifications
- Server-side promo validation
- Admin and customer audit logs
- Real shipping-provider integration
- Image hosting and media management

## Author

Developed by **Syed Alauddin Shamim**.
