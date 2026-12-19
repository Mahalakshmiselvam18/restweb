# Ex.05 Complex Problem: Restaurant Website
## Date:19.12.2026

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
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Maha Restaurant - Menu</title>
    <link rel="stylesheet" href="site.css">
    <link rel="stylesheet" href="menu.css">
</head>
<body>
    <header>
        <h1>Maha Restaurant</h1>
        <p>Indian Restaurant</p>
    </header>

    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html" aria-current="page">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <main>
        <h2>Our Menu</h2>
        <p>Fresh food at reasonable prices.</p>

        <h3>Starters</h3>
        <div class="food">
            <img src="Beef and Vegetable Kabobs with Lemon Herb Marinade.jpg" alt="Beef and Vegetable Kabobs">
            <h4>Beef &amp; Vegetable Kabobs</h4>
            <p>Rs. 150</p>
        </div>
        <div class="food">
            <img src="Brunch 😜😜.jpg" alt="Restaurant Brunch Platter">
            <h4>Restaurant Brunch Platter</h4>
            <p>Rs. 180</p>
        </div>

        <h3>Main Course</h3>
        <div class="food">
            <img src="Hyderabadi Mutton Biryani in all its royal….jpg" alt="Hyderabadi Mutton Biryani">
            <h4>Hyderabadi Mutton Biryani</h4>
            <p>Rs. 220</p>
        </div>
        <div class="food">
            <img src="pasta.jpg" alt="Creamy White Sauce Pasta">
            <h4>Creamy White Sauce Pasta</h4>
            <p>Rs. 160</p>
        </div>
        <div class="food">
            <img src="979532987709519498.jpg" alt="Spicy Egg Noodles">
            <h4>Spicy Egg Noodles</h4>
            <p>Rs. 140</p>
        </div>
        <div class="food">
            <img src="982488474991347486.jpg" alt="Chicken Pizza">
            <h4>Chicken Pizza</h4>
            <p>Rs. 260</p>
        </div>
        <div class="food">
            <img src="956592777178761920.jpg" alt="Chef's Special Biryani">
            <h4>Chef's Special Biryani</h4>
            <p>Rs. 200</p>
        </div>

        <h3>Desserts</h3>
        <div class="food">
            <img src="Decadent Dairy-Free Chocolate Mousse – Rich, Smooth &amp; Delicious!.jpg" alt="Chocolate Mousse">
            <h4>Chocolate Mousse</h4>
            <p>Rs. 120</p>
        </div>
        <div class="food">
            <img src="Rasmalai Recipe, How to make best soft Rasmalai at home.jpg" alt="Rasmalai">
            <h4>Rasmalai</h4>
            <p>Rs. 100</p>
        </div>
        <div class="food">
            <img src="The Best Custard Gulab Jamun (Indian Fusion Dessert).jpg" alt="Custard Gulab Jamun">
            <h4>Custard Gulab Jamun</h4>
            <p>Rs. 110</p>
        </div>
    </main>
        
    <footer>
        <p>Maha Restaurant</p>
        <p>Designed by MAHALAKSHMI S</p>
    </footer>
</body>
</html>
```
```
.food {
    display: inline-flex;
    width: min(250px, calc(100% - 24px));
    min-height: 280px;
    flex-direction: column;
    margin: 10px;
    padding: 12px;
    overflow: hidden;
    border: 1px solid var(--border);
    border-radius: 14px;
    background: var(--paper);
    box-shadow: var(--shadow);
    text-align: left;
    vertical-align: top;
    transition: transform 160ms ease, box-shadow 160ms ease;
}

.food:hover {
    transform: translateY(-4px);
    box-shadow: 0 16px 34px rgba(64, 39, 27, 0.16);
}

.food img {
    width: 100%;
    height: 160px;
    border-radius: 9px;
    background: var(--cream);
    object-fit: cover;
}

.food h4 {
    margin: 12px 0 2px;
    color: var(--brown);
    font-size: 1.05rem;
}

.food p {
    margin: auto 0 0;
    color: var(--orange-dark);
    font-weight: 700;
}

main > h3 {
    margin: 36px 0 8px;
    color: var(--brown);
    font-family: Georgia, "Times New Roman", serif;
    font-size: 1.55rem;
}
```
```
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Maha Restaurant - Home</title>
    <link rel="stylesheet" href="site.css">
    <link rel="stylesheet" href="home.css">
</head>
<body>
    <header>
        <h1>Maha Restaurant</h1>
        <p>Indian Restaurant</p>
    </header>

    <nav>
        <a href="index.html" aria-current="page">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <main>
        <div class="banner">
            <h2>Welcome to Maha Restaurant</h2>
            <p>Enjoy fresh and tasty Indian food with your family and friends.</p>
            <a class="button" href="menu.html">Explore Our Menu</a>
        </div>
        <section class="services" aria-labelledby="services-title">
            <h2 id="services-title">Good food, your way</h2>
            <p>Join us for a relaxed dine-in meal, pick up a takeaway, or arrange home delivery.</p>
            <div class="service-list">
                <span>Dine in</span>
                <span>Takeaway</span>
                <span>Home delivery </span>
            </div>
        </section>
    </main>

    <footer>

        <p>Maha Restaurant</p>
        <p>Designed by MAHALAKSHMI S</p>
    </footer>
</body>
</html>
```
```
.banner {
    min-height: 390px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 48px 24px;
    border-radius: 18px;
    background-image: linear-gradient(90deg, rgba(33, 20, 15, 0.76), rgba(33, 20, 15, 0.35)), url("Brunch 😜😜.jpg");
    background-size: cover;
    background-position: center;
    box-shadow: var(--shadow);
    color: #fff;
}

.banner h2 {
    max-width: 720px;
    margin: 0 0 12px;
    color: #fff;
    font-family: Georgia, "Times New Roman", serif;
    font-size: clamp(2.2rem, 6vw, 3.8rem);
    line-height: 1.15;
}

.banner p {
    max-width: 560px;
    margin: 0 0 24px;
    font-size: 1.1rem;
}

.banner .button {
    padding: 12px 22px;
    border-radius: 999px;
    background: var(--orange);
    color: #fff;
    font-weight: 700;
    text-decoration: none;
    transition: background-color 160ms ease, transform 160ms ease;
}

.banner .button:hover {
    transform: translateY(-2px);
    background: var(--orange-dark);
}

.services {
    margin-top: 36px;
    padding: 26px;
    border: 1px solid var(--border);
    border-radius: 16px;
    background: var(--paper);
    box-shadow: var(--shadow);
}

.services h2 {
    margin: 0 0 6px;
    color: var(--brown);
    font-family: Georgia, "Times New Roman", serif;
}

.services p {
    margin: 0 0 18px;
    color: var(--muted);
}

.service-list {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 10px;
}

.service-list span {
    padding: 7px 15px;
    border-radius: 999px;
    background: var(--cream);
    color: var(--brown);
    font-weight: 600;
}

@media (max-width: 600px) {
    .banner {
        min-height: 340px;
    }
}
```
```
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Maha Restaurant - Contact Us</title>
    <link rel="stylesheet" href="site.css">
    <link rel="stylesheet" href="contact.css">
</head>
<body>
    <header>
        <h1>Maha Restaurant</h1>
        <p>Indian Restaurant</p>
    </header>

    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html" aria-current="page">Contact Us</a>
    </nav>

    <main>
        <h2>Contact Us</h2>
        <p>Questions, takeaway orders, or a table booking? Get in touch.</p>
        <div class="contact">
            <section class="contact-item">
                <h3>Visit us</h3>
                <address>10 Main Road, Anna Nagar<br>Chennai, Tamil Nadu 600040</address>
            </section>
            <section class="contact-item">
                <h3>Call us</h3>
                <a href="tel:+914400000000">+91 44 0000 0000</a>
            </section>
            <section class="contact-item">
                <h3>Email us</h3>
                <a href="mailto:maha.restaurant@example.com">maha.restaurant@example.com</a>
            </section>
            <section class="contact-item">
                <h3>Opening hours</h3>
                <p>Every day, 11:00 AM - 10:00 PM</p>
            </section>
        </div>
    </main>

    <footer>
        <p> Restaurant</p>
        <p>Maha Restaurant</p>
        <p>Designed by MAHALAKSHMI S</p>
    </footer>
</body>
</html>
```
```
.contact {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 12px;
    max-width: 760px;
    margin: 28px auto 0;
    padding: 20px;
    border: 1px solid var(--border);
    border-radius: 16px;
    background: var(--paper);
    box-shadow: var(--shadow);
    text-align: left;
}

.contact-item {
    padding: 16px;
    border-radius: 10px;
    background: var(--cream);
}

.contact-item h3 {
    margin: 0 0 5px;
    color: var(--brown);
}

.contact-item p,
.contact-item address {
    margin: 0;
    color: var(--muted);
    font-style: normal;
}

.contact-item a {
    color: var(--orange-dark);
    font-weight: 600;
    text-decoration-thickness: 1px;
    text-underline-offset: 3px;
}

.contact .sample-note {
    grid-column: 1 / -1;
    margin: 0;
    padding: 8px 0 0;
    color: var(--muted);
    font-size: 0.9rem;
    text-align: center;
}
@media (max-width: 600px) {
    .contact {
        grid-template-columns: 1fr;
        padding: 14px;
    }

    .contact .sample-note {
        grid-column: auto;
    }
}
```
```
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Maha Restaurant - Administration</title>
    <link rel="stylesheet" href="site.css">
    <link rel="stylesheet" href="administration.css">
</head>
<body>
    <header>
        <h1>Maha Restaurant</h1>
        <p>Indian Restaurant</p>
    </header>

    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html" aria-current="page">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <main>
       
        <h2>Our Administration</h2>
        <p>Meet our fictional restaurant team, illustrated with the cinema-star photos in our gallery.</p>
        <div class="team">
            <div class="person">
                <img src="vijay Thalapathy.jpg" alt="Vijay Thalapathy">
                <h3>Vijay Thalapathy</h3>
                <p>General Manager</p>
            </div>
            <div class="person">
                <img src="Samantha Ruth Prabhu.jpg" alt="Samantha Ruth Prabhu">
                <h3>Samantha Ruth Prabhu</h3>
                <p>Operations Manager</p>
            </div>
            <div class="person">
                <img src="Nicholas Leister _ Nick _ Culpa Mia (2023) _ My Fault (2023) _ Gabriel Guevara.jpg" alt="Gabriel Guevara">
                <h3>Gabriel Guevara</h3>
                <p>Guest Experience Manager</p>
            </div>
            <div class="person">
                <img src="Mamitha Baiju.jpg" alt="Mamitha Baiju">
                <h3>Mamitha Baiju</h3>
                <p>Hospitality Manager</p>
            </div>
          
        </div>
    </main>

    <footer>
        <p>Maha Restaurant</p>
        <p>Designed by MAHALAKSHMI S</p>
    </footer>
</body>
</html>
```
```
.team {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
    gap: 18px;
    margin: 30px auto 0;
}

.person {
    padding: 16px;
    border: 1px solid var(--border);
    border-radius: 16px;
    background: var(--paper);
    box-shadow: var(--shadow);
    transition: transform 160ms ease;
}

.person:hover {
    transform: translateY(-4px);
}

.person img {
    width: 100%;
    height: 230px;
    border-radius: 11px;
    background: var(--cream);
    object-fit: cover;
    object-position: center 30%;
}

.person h3 {
    margin: 12px 0 2px;
    color: var(--brown);
    font-family: Georgia, "Times New Roman", serif;
}

.person p {
    margin: 0;
    color: var(--muted);
}
```


## OUTPUT:
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)
![alt text](image-5.png)
## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
