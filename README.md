# sohigh-leathers.github.io<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Store</title>

<style>
body{
    font-family:Arial,sans-serif;
    margin:0;
    background:#f5f5f5;
}

header{
    background:#0d6efd;
    color:white;
    text-align:center;
    padding:20px;
}

.container{
    display:flex;
    justify-content:center;
    flex-wrap:wrap;
    gap:20px;
    padding:30px;
}

.product{
    background:white;
    width:250px;
    border-radius:10px;
    box-shadow:0 0 10px rgba(0,0,0,.15);
    overflow:hidden;
}

.product img{
    width:100%;
    height:200px;
    object-fit:cover;
}

.product h3{
    margin:10px;
}

.product p{
    margin:10px;
    color:#555;
}

.price{
    color:green;
    font-size:22px;
    font-weight:bold;
}

button{
    width:100%;
    padding:15px;
    border:none;
    background:#0d6efd;
    color:white;
    cursor:pointer;
    font-size:16px;
}

button:hover{
    background:#084298;
}
</style>

</head>
<body>

<header>
<h1>My Online Store</h1>
</header>

<div class="container">

<div class="product">
<img src="https://via.placeholder.com/250x200" alt="Headphones">
<h3>Wireless Headphones</h3>
<p class="price">$39</p>
<p>High-quality wireless headphones.</p>
<button onclick="buy('Wireless Headphones')">Buy Now</button>
</div>

<div class="product">
<img src="https://via.placeholder.com/250x200" alt="Watch">
<h3>Smart Watch</h3>
<p class="price">$79</p>
<p>Modern smartwatch with fitness tracking.</p>
<button onclick="buy('Smart Watch')">Buy Now</button>
</div>

<div class="product">
<img src="https://via.placeholder.com/250x200" alt="Shoes">
<h3>Running Shoes</h3>
<p class="price">$59</p>
<p>Comfortable sports shoes.</p>
<button onclick="buy('Running Shoes')">Buy Now</button>
</div>

</div>

<script>
function buy(product){
    alert("You selected: " + product);
}
</script>

</body>
</html>
