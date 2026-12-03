# Ex04 Time Table
# Date:03.12.2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
views.py

from django.shortcuts import render

def home(request):
    return render(request, 'time.html')


urls.py

from django.contrib import admin
from django.urls import path

from slotapp import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', views.home, name='home')
]

time.html

{% load static %}
<!DOCTYPE html>
<html>
<head>
    <title>Timetable</title>
    <style>
        body {
            font-size: 12px;
            margin: 8px;
        }

        h3 {
            font-size: 16px;
            margin: 8px 0;
        }

        table {
            font-size: 12px;
            padding: 4px;
        }
    </style>
</head>

<body>

<center>
    <img src="{% static 'logo.png' %}" alt="Logo" height="90" width="500">
</center>

<h3 align="center">
    WEEKLY TIME TABLE - Sharath K C (26010717)
</h3>

<table align="center" border="5" cellpadding="5" cellspacing="1" bgcolor="cyan">

<tr>
    <th bgcolor="yellow">DAY</th>
    <th bgcolor="yellow">8:00 - 9:30</th>
    <th bgcolor="yellow">9:45 - 11:15</th>
    <th bgcolor="yellow">11:30 - 1:00</th>
    <th bgcolor="yellow">1:15 - 2:45</th>
    <th bgcolor="yellow">3:00 - 4:30</th>
</tr>

<tr>
    <th bgcolor="yellow">MONDAY</th>
    <td>WEB APPLICATION</td>
    <td>PYTHON PROGRAMMING</td>
    <td rowspan="7" align="center">
        L<br>U<br>N<br>C<br>H
    </td>
    <td>FREE SLOT</td>
    <td>FREE SLOT</td>
</tr>

<tr>
    <th bgcolor="yellow">TUESDAY</th>
    <td>WEB APPLICATION</td>
    <td>COMPUTER ARCHITECT</td>
    <td>CALCULUS AND MATRIX ALGEBRA</td>
    <td>PYTHON PROGRAMMING</td>
</tr>

<tr>
    <th bgcolor="yellow">WEDNESDAY</th>
    <td>CALCULUS AND MATRIX ALGEBRA</td>
    <td>FREE SLOT</td>
    <td>FREE SLOT</td>
    <td>FREE SLOT</td>
</tr>

<tr>
    <th bgcolor="yellow">THURSDAY</th>
    <td>COMPUTER ARCHITECT</td>
    <td>JAPANESE N5</td>
    <td>CYBER LAW AND COMPLIANCE</td>
    <td>FREE SLOT</td>
</tr>

<tr>
    <th bgcolor="yellow">FRIDAY</th>
    <td>PYTHON PROGRAMMING</td>
    <td>FREE SLOT</td>
    <td>FREE SLOT</td>
    <td>FREE SLOT</td>
</tr>

<tr>
    <th bgcolor="yellow">SATURDAY</th>
    <td>CYBER LAW AND COMPLIANCE</td>
    <td>CAREER DEVELOPMENT</td>
    <td>WEB APPLICATION</td>
    <td>JAPANESE N5</td>
</tr>

<tr>
    <th bgcolor="yellow">SUNDAY</th>
    <td>HOLIDAY</td>
    <td>HOLIDAY</td>
    <td>HOLIDAY</td>
    <td>HOLIDAY</td>
</tr>

</table>


<table border="1" cellpadding="5" cellspacing="0" align="center" style="margin-top: 12px;">

<tr>
    <th>S.NO</th>
    <th>SUBJECT CODE</th>
    <th>SUBJECT NAME</th>
</tr>

<tr>
    <td>1</td>
    <td>19MA201</td>
    <td>CALCULUS AND MATRIX ALGEBRA</td>
</tr>

<tr>
    <td>2</td>
    <td>19EY708</td>
    <td>CAREER DEVELOPMENT</td>
</tr>

<tr>
    <td>3</td>
    <td>19AI301</td>
    <td>PYTHON PROGRAMMING</td>
</tr>

<tr>
    <td>4</td>
    <td>19AI414</td>
    <td>WEB APPLICATION</td>
</tr>

<tr>
    <td>5</td>
    <td>19CS418</td>
    <td>CYBER LAW AND COMPLIANCE</td>
</tr>

<tr>
    <td>6</td>
    <td>19CS305</td>
    <td>COMPUTER ARCHITECTURE</td>
</tr>

<tr>
    <td>7</td>
    <td>19GE624</td>
    <td>JAPANESE N5</td>
</tr>

</table>


</body>
</html>

```
# OUTPUT
![alt text](<Screenshot 2026-12-03 222805.png>)
# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
