<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Animated Website</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header>
    <nav>
      <div class="logo animate__animated animate__fadeInDown">
        <a href="#">
          <img src="logo.png" alt="Logo">
        </a>
      </div>
      <ul>
        <li><a href="#" class="animate__animated animate__fadeInLeft">Home</a></li>
        <li><a href="#" class="animate__animated animate__fadeInLeft animate__delay-1s">About</a></li>
        <li><a href="#" class="animate__animated animate__fadeInLeft animate__delay-2s">Services</a></li>
        <li><a href="#" class="animate__animated animate__fadeInLeft animate__delay-3s">Contact</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <section class="hero">
      <h1 class="animate__animated animate__fadeInUp">Welcome to Our Animated Website</h1>
      <p class="animate__animated animate__fadeInUp animate__delay-1s">Experience the power of animations.</p>
      <a href="#" class="btn animate__animated animate__pulse animate__infinite">Get Started</a>
    </section>

    <section class="features">
      <div class="feature animate__animated animate__zoomIn">
        <img src="feature1.jpg" alt="Feature 1">
        <h3>Feature 1</h3>
        <p>Description of Feature 1 goes here.</p>
      </div>
      <div class="feature animate__animated animate__zoomIn animate__delay-1s">
        <img src="feature2.jpg" alt="Feature 2">
        <h3>Feature 2</h3>
        <p>Description of Feature 2 goes here.</p>
      </div>
      <div class="feature animate__animated animate__zoomIn animate__delay-2s">
        <img src="feature3.jpg" alt="Feature 3">
        <h3>Feature 3</h3>
        <p>Description of Feature 3 goes here.</p>
      </div>
    </section>
  </main>

  <footer class="animate__animated animate__fadeInUp">
    <p>&copy; 2023 Your Animated Website. All rights reserved.</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>