# Ex07 Smiley Drawing using HTML5 Canvas
## Date: 06-12-2026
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
```
<!DOCTYPE html>
<html>
<head>
    <title>Smiley</title>
    <style>
        body { display: flex; justify-content: center; align-items: center; height: 100vh; background: #fff3e0; }
        canvas { background: #e3f2fd; border-radius: 10px; }
    </style>
</head>
<body>
    <canvas id="c" width="300" height="300"></canvas>
    <script>
        const ctx = document.getElementById("c").getContext("2d");

        // face
        ctx.beginPath();
        ctx.arc(150, 150, 100, 0, 2 * Math.PI);
        ctx.fillStyle = "orange";
        ctx.fill();
        ctx.stroke();

        // eyes
        ctx.fillStyle = "black";
        ctx.beginPath(); ctx.arc(115, 120, 10, 0, 2 * Math.PI); ctx.fill();
        ctx.beginPath(); ctx.arc(185, 120, 10, 0, 2 * Math.PI); ctx.fill();

        // smile
        ctx.beginPath();
        ctx.arc(150, 150, 50, 0, Math.PI);
        ctx.lineWidth = 4;
        ctx.stroke();
    </script>
</body>
</html>
```


## OUTPUT

<img width="1777" height="972" alt="Screenshot 2026-12-06 192145" src="https://github.com/user-attachments/assets/181570d0-36ae-473c-b207-41dd1a5ea1eb" />


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
