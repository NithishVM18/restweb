# Ex.05 Complex Problem: Restaurant Website
## Date:29-11-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
home.html

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>South Spices</title>
  <link rel="stylesheet" href= 'home.css'>
</head>
<body>
<div class="page">
  <nav>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </nav>

  <h1 class="title">South Spices</h1>
  <h2 class="tagline">The taste of South India!</h2>
  <p class="quote">"Where every bite brings the aroma of home."</p>
  <p class="about">A traditional South Indian restaurant serving crispy dosas, soft idlis, flavourful sambar, spicy Chettinad chicken, biryani .</p>

  <div class="gallery">
    <img src="interior1.jpg" alt="Restaurant interior">
    <img src="interior2.jpg" alt="Restaurant dining area">
  </div>

  <footer>&copy; NITHISH V M - (26018775)</footer>
</div>
</body>
</html>

home.css

* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: "Times New Roman", serif;
  background: url("food.jpg")repeat;
  background-size:cover;
  color: white;
}






.page { min-height: 100vh; padding: 20px 25px 60px; position: relative; }

nav {
  width: 595px;
  margin-left: auto;
  background: #fff8e1;
  border: 2px solid black;
  padding: 14px 0;
  display: flex;
  justify-content: space-around;
}
nav a { color: #8b2500; font-size: 18px; text-decoration: underline; }

h1.title {
  font-family: Verdana, Geneva, sans-serif;
  font-size: 100px;
  font-weight: bold;
  color: #ffe082;
  margin: 10px 0 20px 25px;
  text-transform: uppercase;
}

footer {
  position: fixed;
  bottom: 0; left: 0;
  width: 100%;
  background: #808080;
  color: black;
  text-align: center;
  padding: 1px 0;
  font-size: 17px;
  
}


/* Home page */
.tagline { font-family: Verdana, sans-serif; font-size: 45px; margin: -25px 0 20px 30px; font-weight: normal; }
.quote   { text-align: center; font-family: Verdana, sans-serif; font-style: italic; font-size: 22px; }
.about   { text-align: center; font-family: Verdana, sans-serif; font-size: 22px; padding: 0 20px; }
.gallery { display: flex; justify-content: space-around; margin-top: 25px; }
.gallery img { width: 45%; height: 310px; object-fit: cover; }

menu.html

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Menu</title>
  <link rel="stylesheet" href="menu.css">
</head>
<body>
<div class="page">
  <nav>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </nav>

  <h1 class="title">Menu</h1>

  
  <div class="cards">
    <div class="card menu-card"><img src="images/Mysore Masala Dosa.jpg" alt="Masala Dosa"><h3>Masala Dosa</h3><p>Rs. 90</p></div>
    <div class="card menu-card"><img src="images/idly.jpg" alt="Idli"><h3>Idli</h3><p>Rs. 60</p></div>
    <div class="card menu-card"><img src="images/sambar rice.jpg" alt="Sambar Rice"><h3>Sambar Rice</h3><p>Rs. 100</p></div>
     <div class="card menu-card"><img src="images/chicken biriyani.jpg" alt="Chicken Biryani"><h3>Chicken Biryani</h3><p>Rs. 180</p></div>
    <div class="card menu-card"><img src="images/Chettinad Chicken Curry.jpg" alt="Chettinad Chicken"><h3>Chettinad Chicken</h3><p>Rs. 220</p></div>
    <div class="card menu-card"><img src="images/Parotta.jpg" alt="Parotta & Salna"><h3>Parotta & Salna</h3><p>Rs. 150</p></div>
    <div class="card menu-card"><img src="images/peper chicken.jpg" alt="Pepper Chicken"><h3>Pepper Chicken</h3><p>Rs. 210</p></div>
  </div>
  </div>

   

  <footer>&copy; NITHISH V M - (26018775)</footer>
</div>
</body>
</html>

menu.css

* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: "Times New Roman", serif;
  background: url("C:\Users\acer\restweb\nithish\myapp\static\food.jpg") no-repeat center center fixed;
  background-size: cover;
  color: white;
}

.page { min-height: 100vh; padding: 20px 25px 60px; position: relative; }

nav {
  width: 595px;
  margin-left: auto;
  background: #fff8e1;
  border: 2px solid black;
  padding: 14px 0;
  display: flex;
  justify-content: space-around;
}
nav a { color: #8b2500; font-size: 18px; text-decoration: underline; }

h1.title {
  font-family: Verdana, Geneva, sans-serif;
  font-size: 100px;
  font-weight: bold;
  color: #ffe082;
  margin: 10px 0 20px 25px;
  text-transform: uppercase;
}

footer {
  position: absolute;
  bottom: 0; left: 0;
  width: 100%;
  background: #808080;
  color: black;
  text-align: center;
  padding: 2px 0;
  font-size: 17px;
}

/* Menu page */

.cards { display: flex; gap: 12px; justify-content: center; margin-top: 30px; }
.card { background: #fff3d6; color: black; border-radius: 12px; padding: 20px 20px 18px; text-align: center; flex: 1; }
.card h3 { margin: 15px 0 12px; font-size: 24px; }
.card p  { margin: 0; font-size: 17px; }

.menu-card img { width: 100%; height: 188px; object-fit: cover; border-radius: 8px; }

/* Veg / Non-veg section headings */
.section-title { font-family: Verdana, sans-serif; font-size: 30px; color: #ffe082; margin: 35px 0 0 35px; }
.menu-card h3 { font-size: 20px; }

admin.html

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Admin</title>
  <link rel="stylesheet" href="admin.css">
</head>
<body>
<div class="page">
  <nav>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </nav>

  <h1 class="title">Administration Team</h1>
  <div class="cards">
    <div class="card admin-card"><img src="images/Ajith Kumar.jpg" alt="Ajith"><h3>Ajith</h3><p>CEO</p></div>
    <div class="card admin-card"><img src="images/Thalapathy Vijay.jpg" alt="Vijay"><h3>Vijay</h3><p>Marketing Manager</p></div>
    <div class="card admin-card"><img src="images/dhanush.jpg" alt="Dhanush"><h3>Dhanush</h3><p>Operations Manager</p></div>
    <div class="card admin-card"><img src="images/surya.jpg" alt="Surya"><h3>Surya</h3><p>HR Manager</p></div>
    <div class="card admin-card"><img src="images/msd.jpg" alt="Dhoni"><h3>Dhoni</h3><p>Executive Chef</p></div>
    <div class="card admin-card"><img src="images/pradeep.jpg" alt="PR"><h3>PR</h3><p>Customer Service Manager</p></div>
  </div>

  <footer>&copy; NITHISH V M - (26018775)</footer>
</div>
</body>
</html>

admin.css

* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: "Times New Roman", serif;
  background: url("images/food.jpg") no-repeat center center fixed;
  background-size: cover;
  color: white;
}

.page { min-height: 100vh; padding: 20px 25px 60px; position: relative; }

nav {
  width: 595px;
  margin-left: auto;
  background: #fff8e1;
  border: 2px solid black;
  padding: 14px 0;
  display: flex;
  justify-content: space-around;
}
nav a { color: #8b2500; font-size: 18px; text-decoration: underline; }

h1.title {
  font-family: Verdana, Geneva, sans-serif;
  font-size: 100px;
  font-weight: bold;
  color: #ffe082;
  margin: 10px 0 20px 25px;
  text-transform: uppercase;
}

footer {
  position: absolute;
  bottom: 0; left: 0;
  width: 100%;
  background: #808080;
  color: black;
  text-align: center;
  padding: 2px 0;
  font-size: 17px;
}

/* Admin page */

.cards { display: flex; gap: 12px; justify-content: center; margin-top: 30px; }
.card { background: #fff3d6; color: black; border-radius: 12px; padding: 20px 20px 18px; text-align: center; flex: 1; }
.card h3 { margin: 15px 0 12px; font-size: 24px; }
.card p  { margin: 0; font-size: 17px; }

.admin-card img { width: 100%; height: 260px; object-fit: cover; border-radius: 50%; }

contact.html

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Contact</title>
  <link rel="stylesheet" href="contact.css">
</head>
<body>
<div class="page">
  <nav>
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </nav>

  <h1 class="title">Contact</h1>
  <div class="contact-box">
    <h2>Visit us at:</h2>
    <p>South Spices<br>45, Gandhi Road,<br>Chennai, Tamil Nadu 600001<br>India</p>

    <h2>Phone:</h2>
    <p>+91 6385198297 </p>

    <h2>Email ID:</h2>
    <p>southspices123@gmail.com</p>
  </div>

  <footer>&copy; NITHISH V M - (26018775)</footer>
</div>
</body>
</html>

contact.css

* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: "Times New Roman", serif;
  background: url("images/food.jpg") no-repeat center center fixed;
  background-size: cover;
  color: white;
}

.page { min-height: 100vh; padding: 20px 25px 60px; position: relative; }

nav {
  width: 595px;
  margin-left: auto;
  background: #fff8e1;
  border: 2px solid black;
  padding: 14px 0;
  display: flex;
  justify-content: space-around;
}
nav a { color: #8b2500; font-size: 18px; text-decoration: underline; }

h1.title {
  font-family: Verdana, Geneva, sans-serif;
  font-size: 100px;
  font-weight: bold;
  color: #ffe082;
  margin: 10px 0 20px 25px;
  text-transform: uppercase;
}

footer {
  position: absolute;
  bottom: 0; left: 0;
  width: 100%;
  background: #808080;
  color: black;
  text-align: center;
  padding: 2px 0;
  font-size: 17px;
}


/* Contact page */
.contact-box { margin: 60px 0 0 70px; }
.contact-box h2 { font-size: 32px; margin: 40px 0 15px; }
.contact-box p  { font-size: 17px; line-height: 1.15; margin: 0; }




```

## OUTPUT:
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
