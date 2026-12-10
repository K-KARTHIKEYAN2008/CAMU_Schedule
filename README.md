# Ex08 CAMU Schedule using Bootstrap
## Date:10/12/2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
    <head>
        <title>project</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        <h2 align="center"><b>MY CAMU SCHEDULE</b> </h2>
        <h2 align="center">KARTHIKEYAN K (26009165) </h2>
        
        <table class="table">
            <caption align="center">MY TIMETABLE KARTHIKEYAN K (26009165)</caption>
            <tr class="bg-primary">
                <th>Day/Time</th>
                <th>MON</th>
                <th>TUE</th>
                <th>WED</th>
                <th>THU</th>
                <th>FRI</th>
                <th>SAT</th>
            </tr>
            <tr class="bg-warning">
                <th>8.00-9.30</th>
                <td>CA</td>
                <td>CL</td>
                <td>FWAD</td>
                <td>PY</td>
                <td>FWAD</td>
                <td>PY</td>

            </tr>
            <tr class="bg-success">
                <th>9.45-11.15</th>
                <td>PY</td>
                <td>GL</td>
                <td>FREE</td>
                <td>CL</td>
                <td>FREE</td>
                <td>CA</td>
            </tr>
            <tr class="bg-danger">
                <th>12.00-1.00</th>
                <td colspan="6"><center><b>LUNCH</b></center></td>
            </tr>
            <tr class="bg-info">
                <th>1.15-2.45</th>
                <td>FREE</td>
                <td>FREE</td>
                <td>FREE</td>
                <td>MAT</td>
                <td>FREE</td>
                <td>GL</td>
            </tr>
            <tr class="bg-danger">
                <th>3.00-4.30</th>
                <td>FWAD</td>
                <td>FREE</td>
                <td>MAT</td>
                <td>FREE</td>
                <td>BEEE</td>
                <td>FREE</td>
            </tr>
        </table>
```

## OUTPUT:
![alt text](<Screenshot 2026-12-10 093917.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
