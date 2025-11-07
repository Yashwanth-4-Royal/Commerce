# Vibe-Commerce-Mock-Ecom

This repository contains a full-stack mock e-commerce cart app for the Vibe Commerce screening assignment. It includes a Node/Express backend with SQLite persistence and a React frontend. Everything needed to submit (code, README, demo script) is below — copy files into a GitHub repo with `/backend` and `/frontend` folders.

---

## Repo structure

```
/vibe-commerce-mock-ecom
  /backend
    package.json
    server.js
    db.js
    routes/
      products.js
      cart.js
      checkout.js
    .gitignore
  /frontend
    package.json
    public/
      index.html
    src/
      index.js
      App.js
      api.js
      components/
        ProductGrid.js
        CartView.js
        CheckoutModal.js
      styles.css
    .gitignore
  README.md
  DEMO_SCRIPT.md
```

---

# /backend

### package.json

```json
{
  "name": "vibe-backend",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "express": "^4.18.2",
    "sqlite3": "^5.1.6",
    "body-parser": "^1.20.2"
  },
  "devDependencies": {
    "nodemon": "^2.0.22"
  }
}
```

### db.js

```js
const sqlite3 = require('sqlite3').verbose();
const path = require('path');
const dbFile = path.join(__dirname, 'data.sqlite');
const db = new sqlite3.Database(dbFile);

function init() {
  db.serialize(() => {
    db.run(`CREATE TABLE IF NOT EXISTS products (
      id INTEGER PRIMARY KEY,
      name TEXT,
      price REAL
    )`);

    db.run(`CREATE TABLE IF NOT EXISTS cart (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      productId INTEGER,
      qty INTEGER,
      createdAt DATETIME DEFAULT CURRENT_TIMESTAMP
    )`);

    // Insert sample products if table empty
    db.get('SELECT COUNT(*) as c FROM products', (err, row) => {
      if (err) return console.error(err);
      if (row.c === 0) {
        const stmt = db.prepare('INSERT INTO products (name, price) VALUES (?,?)');
        const sample = [
          ['Wireless Mouse', 12.99],
          ['Bluetooth Headset', 29.5],
          ['Laptop Stand', 20.0],
          ['USB-C Cable', 6.75],
          ['Portable Charger 10000mAh', 25.0],
          ['Mechanical Keyboard', 49.99],
          ['Webcam 1080p', 39.0],
          ['Notebook 13-inch Sleeve', 15.0]
        ];
        sample.forEach(p => stmt.run(p[0], p[1]));
        stmt.finalize();
        console.log('Inserted sample products');
      }
    });
  });
}

module.exports = { db, init };
```

### routes/products.js

```js
const express = require('express');
const router = express.Router();
const { db } = require('../db');

router.get('/', (req, res) => {
  db.all('SELECT id, name, price FROM products', (err, rows) => {
    if (err) return res.status(500).json({ error: 'DB error' });
    res.json(rows);
  });
});

module.exports = router;
```

### routes/cart.js

```js
const express = require('express');
const router = express.Router();
const { db } = require('../db');

// Add to cart
router.post('/', (req, res) => {
  const { productId, qty } = req.body;
  if (!productId || !qty) return res.status(400).json({ error: 'productId and qty required' });

  // If product already in cart, update qty
  db.get('SELECT id, qty FROM cart WHERE productId = ?', [productId], (err, row) => {
    if (err) return res.status(500).json({ error: 'DB error' });
    if (row) {
      const newQty = row.qty + qty;
      db.run('UPDATE cart SET qty = ? WHERE id = ?', [newQty, row.id], function(err2) {
        if (err2) return res.status(500).json({ error: 'DB error' });
        res.json({ id: row.id, productId, qty: newQty });
      });
    } else {
      db.run('INSERT INTO cart (productId, qty) VALUES (?,?)', [productId, qty], function(err3) {
        if (err3) return res.status(500).json({ error: 'DB error' });
        res.json({ id: this.lastID, productId, qty });
      });
    }
  });
});

// Get cart with product details + total
router.get('/', (req, res) => {
  const sql = `SELECT cart.id as id, cart.productId, cart.qty, products.name, products.price, (cart.qty * products.price) as lineTotal
               FROM cart JOIN products ON cart.productId = products.id`;
  db.all(sql, (err, rows) => {
    if (err) return res.status(500).json({ error: 'DB error' });
    const total = rows.reduce((s, r) => s + r.lineTotal, 0);
    res.json({ items: rows, total });
  });
});

// Delete item
router.delete('/:id', (req, res) => {
  const id = req.params.id;
  db.run('DELETE FROM cart WHERE id = ?', [id], function(err) {
    if (err) return res.status(500).json({ error: 'DB error' });
    if (this.changes === 0) return res.status(404).json({ error: 'Not found' });
    res.json({ success: true });
  });
});

// Update qty (optional helper)
router.put('/:id', (req, res) => {
  const id = req.params.id;
  const { qty } = req.body;
  if (qty == null) return res.status(400).json({ error: 'qty required' });
  db.run('UPDATE cart SET qty = ? WHERE id = ?', [qty, id], function(err) {
    if (err) return res.status(500).json({ error: 'DB error' });
    if (this.changes === 0) return res.status(404).json({ error: 'Not found' });
    res.json({ success: true });
  });
});

module.exports = router;
```

### routes/checkout.js

```js
const express = require('express');
const router = express.Router();
const { db } = require('../db');

router.post('/', (req, res) => {
  // Expect { cartItems: [ { id, productId, qty } ], name, email }
  const { cartItems, name, email } = req.body;
  if (!cartItems || !Array.isArray(cartItems)) return res.status(400).json({ error: 'cartItems required' });

  // Calculate total from DB (defensive)
  const ids = cartItems.map(i => i.productId);
  if (ids.length === 0) return res.status(400).json({ error: 'Cart is empty' });

  const placeholders = ids.map(() => '?').join(',');
  db.all(`SELECT id, price FROM products WHERE id IN (${placeholders})`, ids, (err, rows) => {
    if (err) return res.status(500).json({ error: 'DB error' });
    const priceMap = {};
    rows.forEach(r => priceMap[r.id] = r.price);
    let total = 0;
    cartItems.forEach(ci => {
      const p = priceMap[ci.productId] || 0;
      total += p * ci.qty;
    });

    const receipt = {
      total,
      timestamp: new Date().toISOString(),
      name: name || null,
      email: email || null,
      items: cartItems
    };

    // Clear cart
    db.run('DELETE FROM cart', (delErr) => {
      if (delErr) console.error('Failed to clear cart', delErr);
      res.json({ receipt });
    });
  });
});

module.exports = router;
```

### server.js

```js
const express = require('express');
const bodyParser = require('body-parser');
const cors = require('cors');
const { init } = require('./db');

const productsRouter = require('./routes/products');
const cartRouter = require('./routes/cart');
const checkoutRouter = require('./routes/checkout');

const app = express();
app.use(cors());
app.use(bodyParser.json());

init();

app.use('/api/products', productsRouter);
app.use('/api/cart', cartRouter);
app.use('/api/checkout', checkoutRouter);

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`Server running on port ${PORT}`));
```

### .gitignore

```
node_modules/
data.sqlite
.env
```

---

# /frontend (React)

### package.json

```json
{
  "name": "vibe-frontend",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "react": "18.2.0",
    "react-dom": "18.2.0",
    "react-scripts": "5.0.1"
  },
  "scripts": {
    "start": "PORT=3000 react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test --env=jsdom"
  }
}
```

> Note: On Windows, `PORT=3000 react-scripts start` might need cross-env; for a simple demo you can run `set PORT=3000 && react-scripts start`.

### public/index.html

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Vibe Commerce Mock Cart</title>
  </head>
  <body>
    <div id="root"></div>
  </body>
</html>
```

### src/index.js

```js
import React from 'react';
import { createRoot } from 'react-dom/client';
import App from './App';
import './styles.css';

const root = createRoot(document.getElementById('root'));
root.render(<App />);
```

### src/api.js

```js
const BASE = process.env.REACT_APP_API || 'http://localhost:5000';

export async function fetchProducts() {
  const res = await fetch(`${BASE}/api/products`);
  return res.json();
}

export async function fetchCart() {
  const res = await fetch(`${BASE}/api/cart`);
  return res.json();
}

export async function addToCart(productId, qty = 1) {
  const res = await fetch(`${BASE}/api/cart`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ productId, qty })
  });
  return res.json();
}

export async function removeFromCart(id) {
  const res = await fetch(`${BASE}/api/cart/${id}`, { method: 'DELETE' });
  return res.json();
}

export async function updateCartItem(id, qty) {
  const res = await fetch(`${BASE}/api/cart/${id}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ qty })
  });
  return res.json();
}

export async function checkout(payload) {
  const res = await fetch(`${BASE}/api/checkout`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload)
  });
  return res.json();
}
```

### src/App.js

```js
import React, { useEffect, useState } from 'react';
import { fetchProducts, fetchCart, addToCart, removeFromCart, updateCartItem, checkout } from './api';
import ProductGrid from './components/ProductGrid';
import CartView from './components/CartView';
import CheckoutModal from './components/CheckoutModal';

export default function App() {
  const [products, setProducts] = useState([]);
  const [cart, setCart] = useState({ items: [], total: 0 });
  const [loading, setLoading] = useState(false);
  const [showCheckout, setShowCheckout] = useState(false);
  const [receipt, setReceipt] = useState(null);

  async function load() {
    setLoading(true);
    const p = await fetchProducts();
    const c = await fetchCart();
    setProducts(p);
    setCart(c);
    setLoading(false);
  }

  useEffect(() => { load(); }, []);

  async function handleAdd(productId) {
    await addToCart(productId, 1);
    const c = await fetchCart();
    setCart(c);
  }

  async function handleRemove(id) {
    await removeFromCart(id);
    const c = await fetchCart();
    setCart(c);
  }

  async function handleQtyChange(id, qty) {
    if (qty <= 0) return;
    await updateCartItem(id, qty);
    const c = await fetchCart();
    setCart(c);
  }

  async function handleCheckout(form) {
    const payload = { cartItems: cart.items.map(i => ({ id: i.id, productId: i.productId, qty: i.qty })), ...form };
    const res = await checkout(payload);
    setReceipt(res.receipt);
    setShowCheckout(false);
    setCart({ items: [], total: 0 });
  }

  return (
    <div className="container">
      <header>
        <h1>Vibe Commerce — Mock Cart</h1>
      </header>
      <main>
        <ProductGrid products={products} onAdd={handleAdd} loading={loading} />
        <CartView items={cart.items || []} total={cart.total || 0} onRemove={handleRemove} onQtyChange={handleQtyChange} onCheckout={() => setShowCheckout(true)} />
      </main>

      {showCheckout && <CheckoutModal onClose={() => setShowCheckout(false)} onSubmit={handleCheckout} />}

      {receipt && (
        <div className="receipt">
          <h3>Receipt</h3>
          <div>Timestamp: {receipt.timestamp}</div>
          <div>Total: ${receipt.total.toFixed(2)}</div>
          <div>Name: {receipt.name}</div>
          <div>Email: {receipt.email}</div>
        </div>
      )}
    </div>
  );
}
```

### src/components/ProductGrid.js

```js
import React from 'react';

export default function ProductGrid({ products, onAdd, loading }) {
  return (
    <section className="products">
      <h2>Products</h2>
      {loading ? <div>Loading...</div> : (
        <div className="grid">
          {products.map(p => (
            <div key={p.id} className="card">
              <div className="name">{p.name}</div>
              <div className="price">${p.price.toFixed(2)}</div>
              <button onClick={() => onAdd(p.id)}>Add to cart</button>
            </div>
          ))}
        </div>
      )}
    </section>
  );
}
```

### src/components/CartView.js

```js
import React from 'react';

export default function CartView({ items, total, onRemove, onQtyChange, onCheckout }) {
  return (
    <aside className="cart">
      <h2>Cart</h2>
      {items.length === 0 ? <div>No items</div> : (
        <div>
          {items.map(i => (
            <div key={i.id} className="cart-item">
              <div className="cname">{i.name}</div>
              <div className="controls">
                <input type="number" value={i.qty} min={1} onChange={(e) => onQtyChange(i.id, Number(e.target.value))} />
                <div className="line">${(i.lineTotal).toFixed(2)}</div>
                <button onClick={() => onRemove(i.id)}>Remove</button>
              </div>
            </div>
          ))}
          <div className="total">Total: ${total.toFixed(2)}</div>
          <button onClick={onCheckout}>Checkout</button>
        </div>
      )}
    </aside>
  );
}
```

### src/components/CheckoutModal.js

```js
import React, { useState } from 'react';

export default function CheckoutModal({ onClose, onSubmit }) {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');

  function submit(e) {
    e.preventDefault();
    onSubmit({ name, email });
  }

  return (
    <div className="modal">
      <div className="modal-content">
        <h3>Checkout</h3>
        <form onSubmit={submit}>
          <label>Name</label>
          <input value={name} onChange={e => setName(e.target.value)} required />
          <label>Email</label>
          <input value={email} onChange={e => setEmail(e.target.value)} type="email" required />
          <div className="actions">
            <button type="submit">Pay (mock)</button>
            <button type="button" onClick={onClose}>Cancel</button>
          </div>
        </form>
      </div>
    </div>
  );
}
```

### src/styles.css

```css
body { font-family: Arial, sans-serif; margin: 0; padding: 0; }
.container { padding: 16px; max-width: 1100px; margin: 0 auto; }
header { display:flex; justify-content:space-between; align-items:center; margin-bottom:16px; }
main { display:flex; gap:16px; }
.products { flex: 2; }
.cart { flex: 1; border-left: 1px solid #ddd; padding-left: 16px; }
.grid { display:grid; grid-template-columns: repeat(auto-fill, minmax(180px,1fr)); gap:12px; }
.card { border:1px solid #ddd; padding:12px; border-radius:6px; }
.card .name { font-weight:600; margin-bottom:6px; }
.card button { margin-top:8px; }
.cart-item { display:flex; justify-content:space-between; align-items:center; padding:8px 0; border-bottom:1px dashed #eee; }
.controls { display:flex; gap:8px; align-items:center; }
.modal { position:fixed; inset:0; background:rgba(0,0,0,0.4); display:flex; justify-content:center; align-items:center; }
.modal-content { background:white; padding:16px; border-radius:8px; width:320px; }
.receipt { margin-top:16px; padding:8px; border:1px solid #ccc; border-radius:6px; }

@media (max-width: 800px) { main { flex-direction:column; } }
```

### frontend .gitignore

```
node_modules/
build/
.env
```

---

# README.md (top-level)

````md
# Vibe Commerce — Mock E-Com Cart

A simple full-stack demo for the Vibe Commerce intern assignment. Backend: Node/Express + SQLite. Frontend: React.

## Features
- List products
- Add / remove / update items in cart
- Checkout (mock) returns a receipt and clears cart
- SQLite persistence for products and cart

## How to run (locally)

### Backend
```bash
cd backend
npm install
npm start
# server runs on http://localhost:5000
````

### Frontend

```bash
cd frontend
npm install
npm start
# app runs on http://localhost:3000
```

> If ports conflict, set `REACT_APP_API` in frontend to point to backend host, or edit `src/api.js`.

## Deliverables to submit

* GitHub repo with `/backend` and `/frontend` folders
* README.md (this file)
* 1-2 minute demo video showing: product list, add to cart, change qty, checkout modal, receipt

## Notes / Bonus

* SQLite is used to keep everything simple and file-based. `data.sqlite` is ignored in `.gitignore` to avoid uploading DB.
* Error handling has basic checks and returns 400/500 errors where appropriate.



---


