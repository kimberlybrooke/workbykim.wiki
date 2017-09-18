<!DOCTYPE html>
<html>
<head>
<style>
/* Navigation */
nav {
  width: 80%;
  margin: 0 auto;
  background: none;
  padding: 0px 0;
  box-shadow:none;
}
nav ul {
  list-style: none;
  text-align: center;
}
nav ul li {
  display: inline-block;
}
nav ul li a {
  display: block;
  padding: 15px;
  text-decoration: none;
  color: #aaa;
  font-weight: 800;
  text-transform: uppercase;
  margin: 0 10px;
}
nav ul li a,
nav ul li a:after,
nav ul li a:before {
  transition: all .5s;
}
nav ul li a:hover {
  color: #555;
}


nav.stroke ul li a,
nav.fill ul li a {
  position: relative;
}
nav.stroke ul li a:after,
nav.fill ul li a:after {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  margin: auto;
  width: 0%;
  content: '.';
  color: transparent;
  background: #aaa;
  height: 0px;
}
nav.stroke ul li a:hover:after {
  width: 100%;
}

nav.fill ul li a {
  transition: all 2s;
}

nav.fill ul li a:after {
  text-align: left;
  content: '.';
  margin: 0;
  opacity: 0;
}
nav.fill ul li a:hover {
  color: #fff;
  z-index: 1;
}
nav.fill ul li a:hover:after {
  z-index: -10;
  animation: fill 1s forwards;
  -webkit-animation: fill 1s forwards;
  -moz-animation: fill 1s forwards;
  opacity: 1;
}


/* images */
.container {
  position: relative;
  width: 33%;
  float: left;
}

.image {
  display: block;
  width: 96%;
  height: 90%;
}

.text {
  opacity: 100%;
  white-space: nowrap; 
  color: white;
  font-size: 25px;
  position: absolute;
  overflow: hidden;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  -ms-transform: translate(-50%, -50%);
}
.overlay {
  position: absolute;
  bottom: 96%;
  left: 0;
  right: 0;
  background-color: #663399;
  overflow: hidden;
  width: 96%;
  height:0;
  transition: .5s ease;
  opacity: 0.8;
}

.container:hover .overlay {
  bottom: 0;
  height: 100%;
}



</style>
</head>
<body background="201.png">

<center><img src="kbd.png" height="50px" width="500px"/><p>
hover over the image to view details.</p></font></center>

<!-- Nav -->
 <nav class="stroke">
    <ul>
      <li><a href="portfolio.html">Home</a></li>
      <li><a href="portfolio_about.html">About</a></li>
      <li><a href="portfolio_prices.html">Prices</a></li>
      <li><a href="#">Contact</a></li>
    </ul>

	<div class="container">
  <img src="LunaNeonSmall.png" class="image">
  <div class="overlay">
    <div class="text"><center>COMMISSION: <br>Luna Luna <br> "For You" cover artwork</center></div>
  </div>
</div> <p>

	<div class="container">
  <img src="lostheartsmall.png"  class="image">
  <div class="overlay">
    <div class="text"><center>FAN ART: <br> CUCO <br> LOST / HEART</center></div>
  </div>
</div> <p>


<div class="container">
  <img src="neonsmall.png"  class="image">
  <div class="overlay">
    <div class="text"><center>FAN ART<br> CUCO <br> Neon Baby</center></div>
  </div>
</div> <p>


<div class="clearfix"></div>
</font>
</body>
</html>

