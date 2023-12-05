<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-rbsA2VBKQhggwzxH7pPCaAqO46MgnOM80zW1RWuH61DGLwZJEdK2Kadq2F9CUG65" crossorigin="anonymous">
    <script>src= 'https://code.jquery.com/jquery-3.7.1.min.js'</script>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header class="header">

      <nav class="navbar navbar-expand-lg bg-light">
        <div class="container-fluid">
          <a class="navbar-brand" href="#">BORCELLE</a>
          <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
            <span class="navbar-toggler-icon"></span>
          </button>
          <div class="collapse navbar-collapse" id="navbarNav">
            <ul class="navbar-nav">
              <li class="nav-item">
                <a class="nav-link active" aria-current="page" href="index.html">Inicio</a>
              </li>
              <li class="nav-item">
                <a class="nav-link" href="historia.html">Historia</a>
              </li>
              <li class="nav-item">
                <a class="nav-link" href="ubicacion.html">Ubicacion</a>
              </li>
              <li class="nav-item">
                <a class="nav-link" href="contacto.html">Contacto</a>
              </li>
              <li class="nav-item">
                <a class="nav-link" href="somos.html">Quienes Somos</a>
              </li>
              <li class="nav-item">
                <a class="nav-link disabled">Disabled</a>
              </li>
            </ul>
          </div>
        </div>
      </nav>
    </nav>

    <img src="img/logo.png" class="logo" alt="">

    </header>
<BR>        </BR>
    <div class="container d-flex justify-content-between align-items-center">
        <h1 class="mb-0">BORCELLE "PASTELERIA ARTESANAL"</h1>

       <br>

    </div>
<br>
<div id="carouselExampleCaptions" class="carousel slide" data-bs-ride="false">
  <div class="carousel-indicators">
    <button type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide-to="0" class="active" aria-current="true" aria-label="Slide 1"></button>
    <button type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide-to="1" aria-label="Slide 2"></button>
    <button type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide-to="2" aria-label="Slide 3"></button>
  </div>
  <div class="carousel-inner">
    <div class="carousel-item active">
      <img src="img/2.jpg" class="d-block w-100" alt="...">
      <div class="carousel-caption d-none d-md-block">
        <h5>El alama de la pasteleria.</h5>
        <p>El fundador de BORCELLE empezo con su negocio a sus 25 años de edad.</p>
      </div>
    </div>
    <div class="carousel-item">
      <img src="img/4.jpeg" class="d-block w-100" alt="...">
      <div class="carousel-caption d-none d-md-block">
        <h5>Variedades</h5>
        <p>Brindarles una variedad de productos.</p>
      </div>
    </div>
    <div class="carousel-item">
      <img src="img/3.jpg" class="d-block w-100" alt="...">
      <div class="carousel-caption d-none d-md-block">
        <h5>La creacion de sus ricos productos</h5>
        <p>los productos son frescos y deliciosos.</p>
      </div>
    </div>
  </div>
  <button class="carousel-control-prev" type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide="prev">
    <span class="carousel-control-prev-icon" aria-hidden="true"></span>
    <span class="visually-hidden">Previous</span>
  </button>
  <button class="carousel-control-next" type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide="next">
    <span class="carousel-control-next-icon" aria-hidden="true"></span>
    <span class="visually-hidden">Next</span>
  </button>
</div>
<br>
<center><div class="card" style="width: 18rem;">
    <img src="img/tienda.png" class="card-img-top" alt="...">
    <div class="card-body">
      <p class="card-text">Nuestra Cafetería es un lugar para recibir a viajeros, dentro y fuera del país, ofrecemos un extenso menú de bebidas, siendo una de nuestras especialidades es la gran variedad de café que podemos dar.
        </p>
    </div>
  </div></center>
  <br>
  <center><input type="button" name="Boton" value="Mas Informacion" id="btn"></center>

<br>
  <section id="intro" class="container">
    <div class="row">
      <div class="col-4 col-12-medium">
        <section class="first">
          <i class="icon solid featured fa-cog"></i>
          <header>
            <img src="img/pa1.jpg" alt="">
            <br>
            <br>
            <h2>Pasteles Coloridos</h2>
          </header>
          <p>Pasteles que te alegraran el dia por sus coloridos sabores y por su puesto una gran variedad de sabores.</p>
        </section>
      </div>
      <div class="col-4 col-12-medium">
        <section class="middle">
          <i class="icon solid featured alt fa-bolt"></i>
          <header>
            <img src="img/1.jpg" class="img1" alt="">
            <br>
            <br>

            <h2>Cafe Capuchino</h2>
          </header>
          <p>Cafe de todo tipo para que tengas una variedad e experiencia unicas.</p>
        </section>
      </div>
      <div class="col-4 col-12-medium">
        <section class="last">
          <i class="icon solid featured alt2 fa-star"></i>
          <header>
            <img src="img/2.jpeg" class="img2" alt="">
            <br>
            <br>
            <h2>Gente Apacionada</h2>
          </header>
          <p>Disfruta de nuestros productos con tus personas favoritas.</p>
        </section>
      </div>
    </div>

  </section>

<footer>
  <div class="container">
    <footer class="py-3 my-4">
      <ul class="nav justify-content-center border-bottom pb-3 mb-3">
        <li class="nav-item"><a href="index.html" class="nav-link px-2 text-muted">Inicio</a></li>
        <li class="nav-item"><a href="historia.html" class="nav-link px-2 text-muted">Historia</a></li>
        <li class="nav-item"><a href="ubicacion.html" class="nav-link px-2 text-muted">Ubicacion</a></li>
        <li class="nav-item"><a href="contacto.html" class="nav-link px-2 text-muted">Contactos</a></li>
        <li class="nav-item"><a href="somos.html" class="nav-link px-2 text-muted">Quienes Somos</a></li>
      </ul>
      <p class="text-center text-muted">&copy; ©Copyright 2023 www.borcellepasteleria.com - All rights reserved.</p>
    </footer>
  </div>
</footer>
  <br>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/js/bootstrap.bundle.min.js" integrity="sha384-kenU1KFdBIe4zVF0s0G1M5b4hcpxyD9F7jL+jjXkk+Q2h455rYXK/7HAuoJl+0I4" crossorigin="anonymous"></script>

  <br>

</body>
</html>
