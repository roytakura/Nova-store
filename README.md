# Nova-store

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>NovaShop Online Store</title>

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family:Arial, sans-serif;
    }

    body{
      background:#f5f5f5;
      color:#222;
    }

    header{
      background:#0f172a;
      color:white;
      padding:20px 40px;
      display:flex;
      justify-content:space-between;
      align-items:center;
      position:sticky;
      top:0;
      z-index:1000;
    }

    header h1{
      font-size:32px;
    }

    nav a{
      color:white;
      text-decoration:none;
      margin-left:20px;
      font-size:16px;
    }

    .hero{
      height:500px;
      background:linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)),
      url('https://images.unsplash.com/photo-1441986300917-64674bd600d8');
      background-size:cover;
      background-position:center;
      display:flex;
      flex-direction:column;
      justify-content:center;
      align-items:center;
      text-align:center;
      color:white;
      padding:20px;
    }

    .hero h2{
      font-size:60px;
      margin-bottom:20px;
    }

    .hero p{
      font-size:22px;
      margin-bottom:25px;
    }

    .hero button{
      padding:15px 35px;
      border:none;
      background:#2563eb;
      color:white;
      font-size:18px;
      border-radius:8px;
      cursor:pointer;
    }

    .section-title{
      text-align:center;
      padding:50px 20px 20px;
      font-size:40px;
      color:#111827;
    }

    .products{
      padding:20px 50px 60px;
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
      gap:25px;
    }

    .card{
      background:white;
      border-radius:12px;
      overflow:hidden;
      box-shadow:0 4px 10px rgba(0,0,0,0.1);
      transition:0.3s;
    }

    .card:hover{
      transform:translateY(-8px);
    }

    .card img{
      width:100%;
      height:250px;
      object-fit:cover;
    }

    .card-content{
      padding:20px;
      text-align:center;
    }

    .card-content h3{
      margin-bottom:10px;
    }

    .price{
      color:#2563eb;
      font-size:22px;
      margin-bottom:15px;
      font-weight:bold;
    }

    .card-content button{
      background:#111827;
      color:white;
      border:none;
      padding:12px 20px;
      border-radius:6px;
      cursor:pointer;
      width:100%;
    }

    .cart{
      position:fixed;
      bottom:20px;
      right:20px;
      background:#2563eb;
      color:white;
      padding:15px 25px;
      border-radius:50px;
      font-size:18px;
      box-shadow:0 5px 12px rgba(0,0,0,0.3);
    }

    footer{
      background:#0f172a;
      color:white;
      text-align:center;
      padding:30px;
      margin-top:50px;
    }

    @media(max-width:768px){
      .hero h2{
        font-size:40px;
      }

      header{
        flex-direction:column;
      }

      nav{
        margin-top:10px;
      }
    }
  </style>
</head>
<body>

<header>
  <h1>NovaShop</h1>

  <nav>
    <a href="#">Home</a>
    <a href="#">Phones</a>
    <a href="#">Clothes</a>
    <a href="#">Accessories</a>
    <a href="#">Contact</a>
  </nav>
</header>

<section class="hero">
  <h2>Welcome to NovaShop</h2>
  <p>Shop Phones, Clothes, Accessories & More</p>

  <button onclick="scrollProducts()">
    Shop Now
  </button>
</section>

<h2 class="section-title">Featured Products</h2>

<section class="products" id="products">

  <!-- PHONES -->

  <div class="card">
    <img src="https://images.unsplash.com/photo-1511707171634-5f897ff02aa9">
    <div class="card-content">
      <h3>iPhone 15 Pro</h3>
      <p class="price">$999</p>
      <button onclick="addToCart('iPhone 15 Pro')">Add to Cart</button>
    </div>
  </div>

  <div class="card">
    <img src="https://images.unsplash.com/photo-1598327105666-5b89351aff97">
    <div class="card-content">
      <h3>Samsung Galaxy S24</h3>
      <p class="price">$850</p>
      <button onclick="addToCart('Samsung Galaxy S24')">Add to Cart</button>
    </div>
  </div>

  <div class="card">
    <img src="https://images.unsplash.com/photo-1510557880182-3d4d3cba35a5">
    <div class="card-content">
      <h3>Google Pixel</h3>
      <p class="price">$699</p>
      <button onclick="addToCart('Google Pixel')">Add to Cart</button>
    </div>
  </div>

  <!-- CLOTHES -->

  <div class="card">
    <img src="https://images.unsplash.com/photo-1521572163474-6864f9cf17ab">
    <div class="card-content">
      <h3>Classic Hoodie</h3>
      <p class="price">$49</p>
      <button onclick="addToCart('Classic Hoodie')">Add to Cart</button>
    </div>
  </div>

  <div class="card">
    <img src="https://images.unsplash.com/photo-1541099649105-f69ad21f3246">
    <div class="card-content">
      <h3>Blue Jeans</h3>
      <p class="price">$59</p>
      <button onclick="addToCart('Blue Jeans')">Add to Cart</button>
    </div>
  </div>

  <div class="card">
    <img src="https://images.unsplash.com/photo-1523398002811-999ca8dec234">
    <div class="card-content">
      <h3>White Sneakers</h3>
      <p class="price">$89</p>
      <button onclick="addToCart('White Sneakers')">Add to Cart</button>
    </div>
  </div>

  <!-- ACCESSORIES -->

  <div class="card">
    <img src="https://images.unsplash.com/photo-1505740420928-5e560c06d30e">
    <div class="card-content">
      <h3>Wireless Headphones</h3>
      <p class="price">$120</p>
      <button onclick="addToCart('Wireless Headphones')">Add to Cart</button>
    </div>
  </div>

  <div class="card">
    <img src="https://images.unsplash.com/photo-1523275335684-37898b6baf30">
    <div class="card-content">
      <h3>Luxury Watch</h3>
      <p class="price">$180</p>
      <button onclick="addToCart('Luxury Watch')">Add to Cart</button>
    </div>
  </div>

  <div class="card">
    <img src="https://images.unsplash.com/photo-1584917865442-de89df76afd3">
    <div class="card-content">
      <h3>Leather Bag</h3>
      <p class="price">$95</p>
      <button onclick="addToCart('Leather Bag')">Add to Cart</button>
    </div>
  </div>

  <!-- MORE PRODUCTS -->

  <div class="card">
    <img src="https://images.unsplash.com/photo-1517336714739-489689fd1ca8">
    <div class="card-content">
      <h3>MacBook Pro</h3>
      <p class="price">$1499</p>
      <button onclick="addToCart('MacBook Pro')">Add to Cart</button>
    </div>
  </div>

  <div class="card">
    <img src="https://images.unsplash.com/photo-1585386959984-a4155224a1ad">
    <div class="card-content">
      <h3>Gaming Chair</h3>
      <p class="price">$250</p>
      <button onclick="addToCart('Gaming Chair')">Add to Cart</button>
    </div>
  </div>

  <div class="card">
    <img src="https://images.unsplash.com/photo-1583394838336-acd977736f90">
    <div class="card-content">
      <h3>Smart Glasses</h3>
      <p class="price">$320</p>
      <button onclick="addToCart('Smart Glasses')">Add to Cart</button>
    </div>
  </div>

</section>

<div class="cart" id="cart">
  Cart: 0 Items
</div>

<footer>
  <h2>UrbanCart Online Store</h2>
  <br>
  <p>Built using HTML, CSS & JavaScript</p>
  <br>
  <p>Perfect for GitHub Portfolio Projects</p>
</footer>

<script>

  let cartCount = 0;

  function addToCart(product){
    cartCount++;

    document.getElementById("cart").innerHTML =
      "Cart: " + cartCount + " Items";

    alert(product + " added to cart!");
  }

  function scrollProducts(){
    document.getElementById("products").scrollIntoView({
      behavior: "smooth"
    });
  }

</script>

</body>
</html>
