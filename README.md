# Sports LB Joma - GitHub Pages Frontend

This is the frontend for the Sports LB Joma e-commerce shop, hosted on GitHub Pages at https://ccunson.github.io

## Files

- `index.html` - Redirects to the storefront
- `sports_lb_joma_shop.html` - Main storefront with products, cart, and checkout
- `admin_orders.html` - Admin dashboard for viewing orders

## Setup

### Important: Backend Configuration

This is a **static frontend** hosted on GitHub Pages. For the store to work, you need to:

1. **Deploy your Node.js backend** from `ccunson/SPORTS-LB-JOMA` to a server (e.g., Railway, Heroku, AWS, DigitalOcean, etc.)

2. **Update the API URLs** in both HTML files:
   - Find `const API_BASE = 'http://localhost:3000'` in each file
   - Replace `http://localhost:3000` with your actual backend URL

   Example:
   ```javascript
   const API_BASE = 'https://your-backend-domain.com';
   ```

3. **Enable CORS** on your backend to allow requests from `https://ccunson.github.io`

## API Endpoints Required

Your backend must provide:

- `GET /api/products` - Get all products
- `GET /api/cart` - Get current cart
- `POST /api/cart/add` - Add item to cart
- `POST /api/cart/clear` - Clear the cart
- `POST /api/checkout/create-session` - Create Stripe checkout session
- `POST /api/admin/orders` - Get all orders (admin)

## Deploying Your Backend

### Option 1: Railway (Recommended)
1. Go to https://railway.app
2. Connect your GitHub repo
3. Set environment variables:
   - `STRIPE_SECRET_KEY` - Your Stripe test key
   - `BASE_URL` - Your Railway app URL
   - `PORT` - 3000
4. Deploy

### Option 2: Heroku
1. Go to https://heroku.com
2. Create a new app
3. Connect GitHub and deploy
4. Set config vars for `STRIPE_SECRET_KEY` and `BASE_URL`

## Live Site

🌐 **Frontend:** https://ccunson.github.io  
🔧 **Backend:** (your deployed server URL)

## Next Steps

1. Deploy your Node.js backend
2. Update `API_BASE` URLs in the HTML files
3. Test the storefront
4. Add your Stripe key to accept real payments
