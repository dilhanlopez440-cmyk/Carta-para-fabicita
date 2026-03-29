<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Carta para Fabicita</title>

<style>
body {
    margin: 0;
    padding: 0;
    font-family: 'Segoe UI', sans-serif;
    overflow: hidden;
    background: black;
    color: white;
}

/* Fondo galaxia animado */
.stars {
    width: 100%;
    height: 100%;
    background: transparent url('https://www.transparenttextures.com/patterns/stardust.png');
    position: absolute;
    animation: moveStars 60s linear infinite;
}

@keyframes moveStars {
    from {background-position: 0 0;}
    to {background-position: 10000px 5000px;}
}

/* Contenido */
.container {
    position: relative;
    z-index: 2;
    text-align: center;
    top: 20%;
    padding: 20px;
}

h1 {
    font-size: 45px;
    animation: fadeIn 3s ease-in-out;
}

p {
    font-size: 20px;
    max-width: 600px;
    margin: auto;
    opacity: 0;
    animation: fadeIn 4s forwards;
    animation-delay: 2s;
}

.mensaje {
    margin-top: 30px;
    font-size: 28px;
    color: #ff8cf0;
    opacity: 0;
    animation: fadeIn 4s forwards;
    animation-delay: 4s;
}

/* Botón */
button {
    margin-top: 40px;
    padding: 15px 25px;
    border: none;
    border-radius: 30px;
    background: #ff4b91;
    color: white;
    font-size: 18px;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    transform: scale(1.1);
    background: #ff1f6d;
}

/* Animación */
@keyframes fadeIn {
    from {opacity: 0; transform: translateY(20px);}
    to {opacity: 1; transform: translate
