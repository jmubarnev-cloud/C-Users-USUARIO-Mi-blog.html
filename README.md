```javascript
import React from "react";
import { BrowserRouter, Routes, Route, Link, useNavigate } from "react-router-dom";
import { configureStore, createSlice } from "@reduxjs/toolkit";
import { Provider, useDispatch, useSelector } from "react-redux";

/* ================= REDUX ================= */

const cartSlice = createSlice({
  name: "cart",
  initialState: { items: [] },
  reducers: {
    addToCart: (state, action) => {
      const item = state.items.find(i => i.id === action.payload.id);
      if (item) {
        item.quantity++;
      } else {
        state.items.push({ ...action.payload, quantity: 1 });
      }
    },
    removeFromCart: (state, action) => {
      state.items = state.items.filter(i => i.id !== action.payload);
    },
    increaseQty: (state, action) => {
      const item = state.items.find(i => i.id === action.payload);
      if (item) item.quantity++;
    },
    decreaseQty: (state, action) => {
      const item = state.items.find(i => i.id === action.payload);
      if (item && item.quantity > 1) item.quantity--;
    }
  }
});

const { addToCart, removeFromCart, increaseQty, decreaseQty } = cartSlice.actions;

const store = configureStore({
  reducer: {
    cart: cartSlice.reducer
  }
});

/* ================= DATA ================= */

const plants = [
  { id: 1, name: "Ficus", price: 20, category: "Indoor" },
  { id: 2, name: "Monstera", price: 25, category: "Indoor" },
  { id: 3, name: "Cactus", price: 15, category: "Succulent" },
  { id: 4, name: "Aloe Vera", price: 18, category: "Medicinal" },
  { id: 5, name: "Snake Plant", price: 22, category: "Indoor" },
  { id: 6, name: "Peace Lily", price: 30, category: "Flowering" }
];

/* ================= NAVBAR ================= */

function Navbar() {
  const items = useSelector(state => state.cart.items);
  const total = items.reduce((acc, i) => acc + i.quantity, 0);

  return (
    <nav style={{ display: "flex", gap: "20px", justifyContent: "center" }}>
      <Link to="/">Inicio</Link>
      <Link to="/products">Plantas</Link>
      <Link to="/cart">Carrito ({total})</Link>
    </nav>
  );
}

/* ================= HOME ================= */

function Home() {
  const navigate = useNavigate();

  return (
    <div style={{ textAlign: "center", padding: "50px" }}>
      <h1>🌱 Paradise Nursery</h1>
      <p>Las mejores plantas para tu hogar</p>
      <button onClick={() => navigate("/products")}>
        Get Started
      </button>
    </div>
  );
}

/* ================= PRODUCTS ================= */

function Products() {
  const dispatch = useDispatch();
  const items = useSelector(state => state.cart.items);

  return (
    <>
      <Navbar />
      <h2>Plantas</h2>

      {plants.map(p => {
        const inCart = items.find(i => i.id === p.id);

        return (
          <div key={p.id}>
            <h3>{p.name}</h3>
            <p>${p.price}</p>

            <button
              disabled={inCart}
              onClick={() => dispatch(addToCart(p))}
            >
              {inCart ? "Añadido" : "Add to Cart"}
            </button>
          </div>
        );
      })}
    </>
  );
}

/* ================= CART ================= */

function Cart() {
  const items = useSelector(state => state.cart.items);
  const dispatch = useDispatch();

  const total = items.reduce(
    (acc, item) => acc + item.price * item.quantity,
    0
  );

  return (
    <>
      <Navbar />
      <h2>Carrito</h2>

      {items.map(item => (
        <div key={item.id}>
          <h3>{item.name}</h3>
          <p>${item.price} x {item.quantity}</p>

          <button onClick={() => dispatch(increaseQty(item.id))}>+</button>
          <button onClick={() => dispatch(decreaseQty(item.id))}>-</button>
          <button onClick={() => dispatch(removeFromCart(item.id))}>
            Eliminar
          </button>
        </div>
      ))}

      <h3>Total: ${total}</h3>

      <Link to="/products">
        <button>Continuar comprando</button>
      </Link>

      <button onClick={() => alert("Próximamente")}>
        Checkout
      </button>
    </>
  );
}

/* ================= APP ================= */

export default function App() {
  return (
    <Provider store={store}>
      <BrowserRouter>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/products" element={<Products />} />
          <Route path="/cart" element={<Cart />} />
        </Routes>
      </BrowserRouter>
    </Provider>
  );
}
```
