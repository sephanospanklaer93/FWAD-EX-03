Ex 03 - CRUD Web Application Development Using Django

AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

DESIGN STEPS

Step 1: Create a Django project and an application.

Step 2:Define the Student model with the required fields (Name and Email).

Step 3:Run migrations to create the database table.

Step 4:Configure URL routing for Home, Add, Update, and Delete operations.

Step 5:Create the home() view to retrieve and display all student records.

Step 6:Create the add() view to insert a new student record into the database.

Step 7:Create the update() view to modify an existing student record using its ID.

Step 8:Create the delete() view to remove a student record using its ID.

Step 9:Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.

Step 10:Run the Django development server and perform all CRUD operations through the web browser.

PROGRAM
```
<html>
    <head>
        <title>Calculation</title>
    </head>
    <body>
        <center>
            <h1>Sephano(26011253)</h1>
            <h2>Customer Churn Rate</h2>

            <form method="POST">
                {% csrf_token %}
                
                <label>Customer Lost:</label>
                <input type="number" value="{{ customerlost }}" name="custLost">
                <br>
                <br>
                
                <label>Initial Customer:</label>
                <input type="number" value="{{ initialcustomer }}" name="initCust">
                <br> 
                <br>
                
                <input type="submit" value="Calculate">
                <br> 
                <br>
                
                <label>Churn Rate:</label>
                <input type="number" value="{{ churn_rate }}">
            </form>
        </center>
    </body>
</html>


views.py
from django.shortcuts import render

def churn_calculator(request):
    customerlost = float(request.POST.get('custLost', '0') or '0')
    initialcustomer = float(request.POST.get('initCust', '0') or '0')

    churn_rate = (customerlost / initialcustomer) * 100 if request.method == 'POST' else 0

    print("Customer Lost =", customerlost)
    print("Initial Customer =", initialcustomer)
    print("Churn Rate =", churn_rate)

    return render(
        request,
        'mojang/area.html',
        {
            'customerlost': customerlost, 
            'initialcustomer': initialcustomer, 
            'churn_rate': churn_rate
        }
    )

urls.py
from django.contrib import admin
from django.urls import path
from mojang import views

urlpatterns = [
    path('', views.churn_calculator, name='churn_calculator'),
]

```
OUTPUT
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bf3c4044-4863-4145-a28c-92821745069d" />

RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.

