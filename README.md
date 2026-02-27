# <span style="font-size: 2.5em;">🍔 Food Order App</span>

<span style="font-size: 1.2em;">A modern, responsive food ordering application built with React 19 and Node.js. Users can browse delicious meals, add them to their cart, and place orders seamlessly. Perfect as a portfolio project to showcase full-stack development skills.</span>

## <span style="font-size: 1.8em;">🚀 Features</span>

🥗 Browse Meals: View a curated list of meals with descriptions, prices, and images

🛒 Shopping Cart: Add/remove items with real-time total calculation

✅ Checkout Process: Secure checkout with form validation for customer details

📦 Order Management: Submit orders to backend for processing

📱 Responsive Design: Works on desktop and mobile

🎨 Modern UI: Clean, intuitive interface with smooth interactions

## <span style="font-size: 1.8em;">🧱 Tech Stack</span>

Frontend: React 19, Vite, CSS

Backend: Node.js, Express.js, JSON-based storage (File System)

Tools: ESLint for code quality, npm for dependency management

## <span style="font-size: 1.8em;">📁 Folder Structure</span>
Food-Order-App/
├─ backend/          → Backend server & APIs
│   ├─ data/         → JSON storage files (meals, orders)
│   ├─ routes/       → API route handlers
│   └─ index.js      → Entry point
├─ frontend/         → React frontend
│   ├─ src/          → Components, pages, styles
│   └─ index.js      → Entry point
├─ package.json      → Project scripts & dependencies
└─ README.md         → Project documentation
## <span style="font-size: 1.8em;">🛠 Installation & Setup</span>

```bash
# Clone the repo
git clone https://github.com/ankurtyagi-dev/Food-Order-App.git
cd Food-Order-App

# Install frontend dependencies
npm install

# Install backend dependencies
cd backend
npm install
cd ..

# Start backend (runs on port 3000)
cd backend && npm start

# Start frontend (runs on port 5173)
cd .. && npm run dev
```

Then open your browser:

- **Frontend**: http://localhost:5173
- **Backend**: http://localhost:3000
## <span style="font-size: 1.8em;">💻 API Endpoints</span>

### GET /meals
Returns a list of available meals

**Response:**
```json
[
  {
    "id": "m1",
    "name": "Mac & Cheese",
    "price": "8.99",
    "description": "Creamy cheddar cheese mixed with perfectly cooked macaroni...",
    "image": "images/mac-and-cheese.jpg"
  }
]
```

### POST /orders
Creates a new order

**Request Body:**
```json
{
  "order": {
    "items": [...],
    "customer": {
      "name": "John Doe",
      "email": "john@example.com",
      "street": "123 Main St",
      "postal-code": "12345",
      "city": "Anytown"
    }
  }
}
```

**Response Example:**
```json
{
  "orderId": "o1",
  "status": "received"
}
```

{
  "orderId": "o1",
  "status": "received"
}
## <span style="font-size: 1.8em;">🎯 Usage</span>

1. Open **http://localhost:5173** in your browser
2. Browse available meals
3. Click **Add to Cart** to add items
4. Open the cart from the header icon
5. Adjust quantities or remove items
6. Proceed to **Checkout**, fill in your details
7. **Submit** your order

## <span style="font-size: 1.8em;">📈 Future Improvements</span>

🔹 Add user authentication & profiles

🔹 Implement database storage (MongoDB or PostgreSQL)

🔹 Add payment integration (Stripe / PayPal)

🔹 Add order status tracking & notifications

🔹 Enhance UI with animations & better mobile UX

## <span style="font-size: 1.8em;">🤝 Contributing</span>

1. Fork the repository
2. Create a feature branch (`git checkout -b feature-name`)
3. Commit your changes (`git commit -m "Add some feature"`)
4. Push to the branch (`git push origin feature-name`)
5. Open a Pull Request

## <span style="font-size: 1.8em;">📄 License</span>

This project is licensed under the MIT License. See the LICENSE file for details.