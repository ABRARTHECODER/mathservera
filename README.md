# Ex.05 Design a Website for Server Side Processing
# Date:08-10-2025
# AIM:
To design a website to calculate the power of a lamp filament in an incandescent bulb in the server side.

# FORMULA:
P = I2R
P --> Power (in watts)
 I --> Intensity
 R --> Resistance

# DESIGN STEPS:
## Step 1:
Clone the repository from GitHub.

## Step 2:
Create Django Admin project.

## Step 3:
Create a New App under the Django Admin project.

## Step 4:
Create python programs for views and urls to perform server side processing.

## Step 5:
Create a HTML file to implement form based input and output.

## Step 6:
Publish the website in the given URL.

# PROGRAM :
```
<!DOCTYPE html>
<html>
<head>
    <title>Power Calculator</title>
    <style>
        body {
            background-color : teal; 
            
        }

        h1 {
            color: rgb(144, 144, 186);
            font-size: 30px;
        }

        .container {
            background-color: #dd7070;  
            width: 500px;
            padding: 60px; 
        }

        label {
            font-size: 26px;
            color: #9c88ffda;
        }

        input {
            width: 80%;
            font-size: 24px;
            border-radius: 8px;
            border: 2px solid #080707;
        }

        button {
            font-size: 24px;
            background-color: rgb(96, 96, 157);
            color: rgb(147, 31, 31);
            border-radius: 10px;
        }

        button:hover {
            background-color: rgb(48, 174, 128);
        }

        h2 {
            color: darkgreen;
            font-size: 24px;
        }
    </style>
</head>
<body>
    <center>
    <h1>Light Bulb Power Calculator</h1>

    <div class="container">
        <form method="POST">
            {% csrf_token %}
            <label>Intensity (I):</label>
            <input type="number" name="intensity" required>

            <label>Resistance (R):</label>
            <input type="number" name="resistance" required>

            <button type="submit">Calculate Power</button>
        </form>

        {% if result %}
            <h2>Power (P) = {{ result }} Watts</h2>
        {% endif %}
    </div>
    </center>
</body>
</html>

views.py
from django.shortcuts import render

def proj(request):
    result = None
    if request.method == "POST":
        try:
            I = float(request.POST.get("intensity"))
            R = float(request.POST.get("resistance"))
            result = (I ** 2) * R
        except:
            result = "Invalid input"
    return render(request, "calc/project.html", {"result": result})

urls.py
from django.contrib import admin
from django.urls import path
from calc import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', views.proj, name='proj'),
]

```
# SERVER SIDE PROCESSING:
![alt text](<Screenshot 2025-10-08 140916.png>)
# HOMEPAGE:
![alt text](<Screenshot 2025-10-08 141348.png>)
# RESULT:
![alt text](<Screenshot 2025-10-08 140732.png>)

The program for performing server side processing is completed successfully.
