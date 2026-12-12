# Ex09 Event Registration Web Application
# Date:
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:

<!DOCTYPE html>
<html>
<head>
    <title>Event Registration</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
    <h1>EVENT 2026</h1>
    <nav>
        <a href="#home">Home</a>
        <a href="#events">Events</a>
        <a href="#register">Register</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section id="home" class="hero">
    <h2>Welcome to Our Event</h2>
    <p>Join us and make unforgettable memories!</p>
    <a href="#register" class="btn">Register Now</a>
</section>

<section id="events">
    <h2>Our Events</h2>

    <div class="events">

        <div class="card">
            <h3>Technical Events</h3>
            <p>Explore coding, AI and technology competitions.</p>
        </div>

        <div class="card">
            <h3>Cultural Events</h3>
            <p>Enjoy music, dance and cultural performances.</p>
        </div>

        <div class="card">
            <h3>Sports Events</h3>
            <p>Participate in exciting sports activities.</p>
        </div>

    </div>
</section>

<section id="register">
    <h2>Event Registration Form</h2>

    <form id="registrationForm">

        <input type="text" id="name"
               placeholder="Enter Your Name" required>

        <input type="email" id="email"
               placeholder="Enter Your Email" required>

        <input type="tel" id="phone"
               placeholder="Enter Phone Number"
               pattern="[0-9]{10}" required>

        <select id="event" required>
            <option value="">Select Event</option>
            <option>Technical Events</option>
            <option>Cultural Events</option>
            <option>Sports Events</option>
        </select>

        <button type="submit">Submit Registration</button>

    </form>

    <p id="message"></p>
</section>

<section id="contact">
    <h2>Contact Us</h2>
    <p>Email: event2026@gmail.com</p>
    <p>Phone: 9876543210</p>
</section>

<footer>
    <p>© 2026 Event Registration. All Rights Reserved.</p>
</footer>

<script src="script.js"></script>

</body>
</html>

# OUTPUT:
<img width="1905" height="657" alt="Screenshot 2026-12-12 085245" src="https://github.com/user-attachments/assets/c6874334-3291-425f-b260-2147d4c4ba65" />
<img width="1886" height="897" alt="Screenshot 2026-12-12 085303" src="https://github.com/user-attachments/assets/0b2e77e7-13dc-4f40-832e-81717316ba37" />


# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
