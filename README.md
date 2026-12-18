# KryonBD — Electronics Storefront

KryonBD is a modern electronics shopping website for discovering and purchasing smartphones, laptops, audio products, wearables, cameras, gaming gear, and accessories.

The website combines a polished storefront with a complete demo shopping experience: customers can search the catalog, compare products, save favorites, build a shopping bag, apply promo codes, enter delivery details, and place an order. A separate hidden admin portal lets the store owner manage orders, products, pricing, stock, promotions, and admin credentials.

This project runs entirely in the browser and is suitable for demos, portfolio projects, and front-end e-commerce prototypes. Product and order data are saved with `localStorage`, so no database or server is required for local use.

## Website at a Glance

| Area | What customers or store owners can do |
| --- | --- |
| Product catalog | Browse 80+ products, filter by category or brand, and search by name |
| Product pages | View specifications and prices, select color/storage options, and see stock |
| Shopping tools | Add items to the bag, create a wishlist, or compare up to three devices |
| Checkout | Enter delivery information, choose Dhaka or outside-Dhaka delivery, and select a payment option |
| Account | View saved devices and check locally recorded orders and their status |
| Admin console | Manage orders, inventory, prices, promotions, and admin credentials from `/admin` |

## What the Website Offers

### Find and Explore Products

- Browse devices from brands such as Apple, Samsung, iQOO, Nothing, Sony, and more.
- Search for a product by name, brand, or category.
- Filter the shop by electronics category or brand.
- Browse flash deals and quick category lists.
- Open a detailed product page with descriptions, ratings, specifications, and available stock.

### Choose and Save Devices

- Select a product's color or finish.
- Select storage or configuration options where available.
- Add a device to the shopping bag.
- Save devices to a wishlist.
- Compare important products side by side.

### Shop and Place an Order

- Review bag items and update quantities.
- Remove items when needed.
- Apply a percentage or fixed-value promo code.
- Choose delivery inside Dhaka or outside Dhaka.
- Enter name, mobile number, email, and delivery address.
- Place an order using:
  - Cash on Delivery
  - bKash
  - Nagad
  - Card / SSLCommerz

> These payment choices are part of the front-end demo. Live payment processing requires a real payment gateway integration.

### View Saved and Purchased Items

- See all wishlist items in one place.
- View orders created through checkout.
- Check order IDs, dates, totals, payment methods, and status.
- Follow statuses from Processing and Confirmed to Shipped, Delivered, or Cancelled.

### Enjoy a Complete Store Experience

- Use responsive layouts on desktop and mobile devices.
- Switch automatically or manually between day and night themes.
- Use animated navigation, product cards, badges, banners, and page transitions.
- Navigate quickly through the mobile bottom dock.
- View customer reviews and shopping trust information.

## Hidden Admin Console

KryonBD has a private `/admin` portal for store management. It is not linked from the public storefront navigation.

The console allows the store owner to:

- View recorded revenue and order totals.
- Change order status.
- Monitor active products and low-stock items.
- Search the catalog.
- Update product prices and inventory.
- Publish custom products.
- Create percentage or fixed-value promo codes.
- Activate, pause, or delete promotions.
- Set up or change the admin ID and password.
- Sign in and sign out of the management portal.

Admin credentials are hashed with SHA-256 and stored in the browser. This is useful for a local demo, but it is not a production authentication system. A live store needs secure server sessions and a backend authorization service.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Browser `localStorage`
- SHA-256 Web Crypto API for demo admin credential hashing
- Vercel static-host configuration

No framework or build process is required.

## Project Structure

```text
.
├── index.html       # Main interactive storefront
├── vercel.json      # Vercel routing, caching, and security headers
├── README.md        # Project documentation
├── web_images/      # Product and storefront images
└── standalone/
    └── index.html   # Standalone copy of the website
```

## Run Locally

### VS Code and Live Server

1. Open the project folder in VS Code.
2. Install the **Live Server** extension by Ritwick Dey.
3. Right-click `index.html` and choose **Open with Live Server**, or click **Go Live**.
4. Open the local address shown in the browser.

The website can also be opened directly from `index.html`, but a local web server is recommended.

### Admin Portal

- Local: `http://127.0.0.1:5500/#/admin` or `http://127.0.0.1:5500/admin`
- Vercel: `https://your-site.vercel.app/admin`

On the first admin visit, create an Admin ID and password. The Admin ID & Password tab is used to change credentials later.

## Deploy to Vercel

### Deploy from GitHub

1. Push or update this repository on GitHub.
2. Import the repository in Vercel.
3. Choose **Other** as the framework preset.
4. Deploy the project.

### Deploy with Vercel CLI

```bash
npx vercel --prod
```

The `/admin` route is handled by `vercel.json` and opens the main single-page application.

## Data and Persistence

The demo stores information in browser `localStorage`, including:

- Shopping bag
- Wishlist
- Product comparisons
- Customer orders
- Store promotions
- Product overrides and custom products
- Admin account and session state
- Theme preference

Saved data belongs to the current browser and website origin. Clearing browser storage removes it, and changes do not synchronize between browsers or devices.

## Before Using It in Production

A live e-commerce deployment would need:

- Real customer and admin authentication
- Server-side authorization
- A database or commerce CMS
- Secure inventory and order storage
- Live payment gateway integration
- Order and delivery notifications
- Server-side promo validation
- Admin and customer audit logs
- Shipping-provider integration
- Reliable image hosting and media management

## Author

Developed by **Syed Alauddin Shamim**.
