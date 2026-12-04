# Ex07 Smiley Drawing using HTML5 Canvas

## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
HTML code:
~~~
<!DOCTYPE html>
<html>
<head>
    <title>Smiley Face Drawing</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <h1>Bala Ganesh S 26010216</h1>

    <div class="container">
        <canvas id="myCanvas" width="400" height="400"></canvas>
    </div>

    <script src="script.js"></script>

</body>
</html>
~~~
CSS code:
~~~
body {
    font-family: Arial, sans-serif;
    background-color: lightblue;
    text-align: center;
}

h1 {
    color: darkblue;
    margin-top: 30px;
}

.container {
    display: flex;
    justify-content: center;
    margin-top: 30px;
}

canvas {
    background-color: white;
    border: 3px solid black;
    border-radius: 10px;
}

~~~
Javascript code:
~~~

const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");

// Draw face
ctx.beginPath();
ctx.arc(200, 200, 150, 0, Math.PI * 2);
ctx.fillStyle = "yellow";
ctx.fill();
ctx.strokeStyle = "black";
ctx.lineWidth = 4;
ctx.stroke();

// Draw left eye
ctx.beginPath();
ctx.arc(150, 150, 15, 0, Math.PI * 2);
ctx.fillStyle = "black";
ctx.fill();

// Draw right eye
ctx.beginPath();
ctx.arc(250, 150, 15, 0, Math.PI * 2);
ctx.fill();


// Draw smiling mouth
ctx.beginPath();
ctx.arc(200, 200, 80, 0, Math.PI);
ctx.strokeStyle = "black";
ctx.lineWidth = 6;
ctx.stroke();

~~~


## OUTPUT

<img width="1406" height="742" alt="image" src="https://github.com/user-attachments/assets/6f6bb79f-e38a-42e9-9806-05623c2fe30e" />


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
