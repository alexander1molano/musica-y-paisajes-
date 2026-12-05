<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MUSICA Y PAISAJES</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            background-color: #f2f2f2;
            margin: 30px;
        }

        h1 {
            color: #333;
        }

        #imagen {
            width: 600px;
            height: 350px;
            margin: 20px auto;
            border: 3px solid #333;
            background-color: #ddd;
            background-size: cover;
            background-position: center;
            display: flex;
            justify-content: center;
            align-items: center;
            color: #333;
            font-size: 20px;
            font-weight: bold;
        }

        .galeria {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
        }

        .galeria img {
            width: 180px;
            height: 120px;
            object-fit: cover;
            cursor: pointer;
            border: 2px solid #555;
            border-radius: 8px;
        }

        .galeria img:hover {
            border-color: blue;
            transform: scale(1.05);
        }
    </style>
</head>

<body>

    <h1>MUSICA Y PAISAJE</h1>

    <div id="imagen">
        Pase el ratón por encima de una imagen para mostrarla aquí
    </div>

    <div class="galeria">

        <img
          src="https://images.unsplash.com/photo-1516280440614-37939bbacd81?w=500"
alt="Equipo de sonido DJ" width="200"
onmouseover="upDate(this)" onmouseout="undo()">

        <img
            src="https://images.unsplash.com/photo-1598488035139-bdbb2231ce04?w=500"
alt="Mezcladora DJ" width="200"
onmouseover="upDate(this)" onmouseout="undo()">


        <img
            src="https://images.unsplash.com/photo-1441974231531-c6227db76b6e?w=600"
            alt="Bosque natural"
            onmouseover="upDate(this)"
            onmouseout="undo()">

        <img
            src="https://images.unsplash.com/photo-1501785888041-af3ef285b470?w=600"
            alt="Lago entre montañas"
            onmouseover="upDate(this)"
            onmouseout="undo()">

    </div>

    <script>

        // Función para mostrar la imagen seleccionada
        function upDate(previewPic) {

            console.log("Evento activado correctamente");

            console.log("Texto alternativo:", previewPic.alt);
            console.log("Fuente de imagen:", previewPic.src);

            let imagen = document.getElementById("imagen");

            imagen.innerHTML = previewPic.alt;

            imagen.style.backgroundImage =
                "url('" + previewPic.src + "')";

        }

        // Función para restaurar el contenido original
        function undo() {

            let imagen = document.getElementById("imagen");

            imagen.style.backgroundImage = "url('')";

            imagen.innerHTML =
                "Pase el ratón por encima de una imagen para mostrarla aquí";

        }

    </script>

</body>
</html>
