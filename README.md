<!DOCTYPE html>
<html lang="es">
<head>
<title>SHILMER HATS</title>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">

<style>

*{
  box-sizing:border-box;
  margin:0;
  padding:0;
}

body{
  font-family:Arial;
  background:#f4f4f4;
}

/* BARRA */
.barra{
  background:black;
  overflow:hidden;
}

.barra a{
  float:left;
  color:white;
  padding:14px;
  text-decoration:none;
  transition:0.3s;
}

.barra a:hover{
  background:#0066ff;
}

.shilmer{
  color:#0066ff;
  font-weight:bold;
}

/* MARCAS */
.marcas{
  background:white;
  text-align:center;
  padding:10px;
  border-bottom:2px solid #0066ff;
}

.logo{
  width:80px;
  margin:5px;
  opacity:0.6;
  transition:0.3s;
}

.logo:hover{
  opacity:1;
  transform:scale(1.1);
}

/* CABECERA */
.cabecera{
  background:black;
  color:white;
  text-align:center;
  padding:40px;
}

.cabecera h1{
  color:#0066ff;
  font-size:45px;
}

.titulo-catalogo{
  text-align:center;
  padding:20px;
}

/* PRODUCTOS */
.fila{
  display:flex;
  flex-wrap:wrap;
  justify-content:center;
}

.columna{
  flex:30%;
  max-width:30%;
  padding:10px;
}

.gorra{
  background:white;
  padding:10px;
  text-align:center;
  border-radius:10px;
  transition:0.3s;
  box-shadow:0 2px 8px rgba(0,0,0,0.1);
}

.gorra:hover{
  transform:translateY(-5px);
}

.foto-gorra{
  width:100%;
  height:170px;
  object-fit:cover;
  border-radius:10px;
}

.boton{
  background:black;
  color:white;
  padding:8px 12px;
  display:inline-block;
  margin-top:8px;
  text-decoration:none;
  border-radius:5px;
  transition:0.3s;
}

.boton:hover{
  background:#0066ff;
}

/* CONTACTO */
.contacto{
  background:white;
  padding:25px;
  margin:15px;
  text-align:center;
  border-radius:10px;
}

.contacto p{
  margin:5px;
}

/* REDES */
.redes{
  margin-top:15px;
}

.redes a{
  display:inline-block;
  margin:5px;
  padding:10px 15px;
  background:black;
  color:white;
  text-decoration:none;
  border-radius:5px;
  transition:0.3s;
}

.redes a:hover{
  background:#0066ff;
}

/* CARRITO */
.carrito{
  background:black;
  color:#0066ff;
  padding:12px;
  border-radius:50%;
  position:fixed;
  bottom:20px;
  right:20px;
  font-size:20px;
}

/* FOOTER */
.footer{
  background:black;
  color:white;
  text-align:center;
  padding:10px;
  margin-top:20px;
}

/* RESPONSIVE */
@media screen and (max-width:600px){

  .columna{
    flex:100%;
    max-width:100%;
  }

  .barra a{
    float:none;
    display:block;
    text-align:center;
  }

}

</style>
</head>

<body>

<!-- BARRA -->
<div class="barra">

  <a href="#" class="shilmer">SHILMER HATS</a>

  <a href="#">INICIO</a>

  <a href="catalogo.html" target="_blank">
    CATÁLOGO
  </a>

  <a href="#marcas">MARCAS</a>

  <a href="#contacto">CONTACTO</a>

</div>

<!-- MARCAS -->
<div class="marcas" id="marcas">

  <h3>MARCAS QUE TENEMOS</h3>

  <img src="dandy hats.jfif" class="logo">

  <img src="barbas hats.jfif" class="logo">

  <img src="31 hats.jfif" class="logo">

  <img src="new era.jfif" class="logo">

</div>

<!-- CABECERA -->
<div class="cabecera">

  <h1>SHILMER HATS</h1>

  <p>Gorras de moda para todos</p>

  <br>

  <a href="catalogo.html"
     target="_blank"
     class="boton">

     VER CATÁLOGO

  </a>

</div>

<!-- CATÁLOGO -->
<div id="catalogo">

  <h2 class="titulo-catalogo">
    NUESTRAS GORRAS
  </h2>

  <div class="fila">

    <!-- GORRA 1 -->
    <div class="columna">
      <div class="gorra">

        <img src="aniversario dh.jpg"
             class="foto-gorra">

        <h4>Dandy Aniversario</h4>

        <p>$1800 MXN</p>

       <div class="carrito">
  <h2>🛒 Carrito</h2>

  <ul id="lista-carrito"></ul>

  <h3>Total: $<span id="total">0</span> MXN</h3>
</div>

      </div>
    </div>

    <!-- GORRA 2 -->
    <div class="columna">
      <div class="gorra">

        <img src="triple d.jfif"
             class="foto-gorra">

        <h4>Dandy TripleD</h4>

        <p>$2400 MXN</p>

        <<button class="boton" onclick="agregarCarrito('Crystals', 2100)">
  AGREGAR
</button>

      </div>
    </div>

    <!-- GORRA 3 -->
    <div class="columna">
      <div class="gorra">

        <img src="ct gala.jfif"
             class="foto-gorra">

        <h4>Barbas Galaxi</h4>

        <p>$18000 MXN</p>

        <button class="boton" onclick="agregarCarrito('Crystals', 2100)">
  AGREGAR
</button>
      </div>
    </div>

    <!-- GORRA 4 -->
    <div class="columna">
      <div class="gorra">

        <img src="scream.jfif"
             class="foto-gorra">

        <h4>Barbas Scream</h4>

        <p>$2899 MXN</p>

        <button class="boton" onclick="agregarCarrito('Crystals', 2100)">
  AGREGAR
</button>

      </div>
    </div>

    <!-- GORRA 5 -->
    <div class="columna">
      <div class="gorra">

        <img src="estrellas.jfif"
             class="foto-gorra">

        <h4>Barbas Rockstar</h4>

        <p>$3000 MXN</p>

       <button class="boton" onclick="agregarCarrito('Crystals', 2100)">
  AGREGAR
</button>

      </div>
    </div>

    <!-- GORRA 6 -->
    <div class="columna">
      <div class="gorra">

        <img src="racing.jfif"
             class="foto-gorra">

        <h4>Barbas Racing</h4>

        <p>$3000 MXN</p>

 <button class="boton" onclick="agregarCarrito('Crystals', 2100)">
  AGREGAR
</button>
      </div>
    </div>

    <!-- GORRA 7 -->
    <div class="columna">
      <div class="gorra">

        <img src="mago roja.jfif"
             class="foto-gorra">

        <h4>El Mago Roja</h4>

        <p>$2100 MXN</p>

   <button class="boton" onclick="agregarCarrito('Crystals', 2100)">
  AGREGAR
</button>

      </div>
    </div>

    <!-- GORRA 8 -->
    <div class="columna">
      <div class="gorra">

        <img src="mago azul.jfif"
             class="foto-gorra">

        <h4>El Mago Azul</h4>

        <p>$2100 MXN</p>

  <button class="boton" onclick="agregarCarrito('Crystals', 2100)">
  AGREGAR
</button>

      </div>
    </div>

    <!-- GORRA 9 -->
    <div class="columna">
      <div class="gorra">

        <img src="cristals.jfif"
             class="foto-gorra">

        <h4>Crystals</h4>

        <p>$2100 MXN</p>

     <button class="boton" onclick="agregarCarrito('Crystals', 2100)">
  AGREGAR
</button>

      </div>
    </div>
  </div>
</div>

<!-- CONTACTO -->
<div class="contacto" id="contacto">

  <h3>CONTÁCTANOS</h3>

  <p>
    Dirección: Calle Morelos #123,
    Centro, Zacatecas
  </p>

  <p>
    Tel: (478) 210-3874
  </p>

  <p>
    Correo: shilmerhats@yahoo.com
  </p>

  <!-- REDES -->
  <div class="redes">

    <!-- INSTAGRAM -->
    <a href="https://www.instagram.com/shilmer_hatsmx"
       target="_blank">

       Instagram

    </a>

    <!-- FACEBOOK -->
    <a href="https://www.facebook.com/shilmerhatsmx"
       target="_blank">

       Facebook

    </a>

    <!-- WHATSAPP -->
    <a href="https://wa.me/524782103874"
       target="_blank">

       WhatsApp

    </a>

  </div>

</div>

<!-- CARRITO -->
<div class="carrito">
  <h2>🛒 Carrito</h2>

  <ul id="lista-carrito"></ul>

  <h3>Total: $<span id="total">0</span> MXN</h3>
</div>
  
</div>

<!-- FOOTER -->
<div class="footer">

  SHILMER HATS - 2026

</div>

</body>
</html>
