# matjari
متجر تجريبي
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>متجري الخاص</title>
    <style>
        /* كود الـ CSS */
        body { font-family: sans-serif; margin: 0; background-color: #f9f9f9; text-align: center; }
        header { background: #2c3e50; color: white; padding: 20px; }
        .products-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 20px; padding: 20px; }
        .product-card { background: white; padding: 20px; border-radius: 10px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
        .add-btn { background: #27ae60; color: white; border: none; padding: 10px; cursor: pointer; border-radius: 5px; }
        .cart-sidebar { position: fixed; left: -300px; top: 0; width: 250px; height: 100%; background: white; transition: 0.3s; box-shadow: 2px 0 5px rgba(0,0,0,0.2); padding: 20px; text-align: right; }
        .cart-sidebar.active { left: 0; }
    </style>
</head>
<body>

<header>
    <h1>متجر البرمجيات 🛒</h1>
    <button onclick="toggleCart()">فتح السلة (<span id="cart-count">0</span>)</button>
</header>

<div class="products-grid" id="products-grid"></div>

<div id="cart-sidebar" class="cart-sidebar">
    <h2>السلة</h2>
    <div id="cart-items-list"></div>
    <hr>
    <h3>الإجمالي: <span id="total-price">0</span> ريال</h3>
    <button onclick="toggleCart()">إغلاق</button>
</div>

<script>
    /* كود الـ JS */
    const products = [
        { id: 1, name: "لابتوب للألعاب", price: 4500 },
        { id: 2, name: "ماوس احترافي", price: 250 },
        { id: 3, name: "شاشة 4K", price: 1200 }
    ];
    let cart = [];

    const grid = document.getElementById('products-grid');
    products.forEach(p => {
        grid.innerHTML += `
            <div class="product-card">
                <h3>${p.name}</h3>
                <p>${p.price} ريال</p>
                <button class="add-btn" onclick="addToCart(${p.id})">أضف للسلة</button>
            </div>
        `;
    });

    function addToCart(id) {
        const item = products.find(p => p.id === id);
        cart.push(item);
        updateUI();
    }

    function updateUI() {
        document.getElementById('cart-count').innerText = cart.length;
        const list = document.getElementById('cart-items-list');
        const totalSpan = document.getElementById('total-price');
        list.innerHTML = '';
        let total = 0;
        cart.forEach(item => {
            total += item.price;
            list.innerHTML += `<p>${item.name} - ${item.price} ريال</p>`;
        });
        totalSpan.innerText = total;
    }

    function toggleCart() {
        document.getElementById('cart-sidebar').classList.toggle('active');
    }
</script>
</body>
</html>
