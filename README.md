# Ex08 CAMU Schedule using Bootstrap
## Date: 20-12-2026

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
    <title>timetable</title>
    </head>
    <body>
<centre>
        
        <h1>Class Slot table -(Keerthana) 26017907</h1>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
  <table class = "table">
    <tr class = "bg-primary">
        <th>Day/Time</th>
        <th>Monday</th>
        <th>Tuseday</th>
        <th>Wednesday</th>
        <th>Thursday</th>
        <th>Friday</th>
        <th>Saturday</th>
    </tr>
    <tr class = "bg-success">
        <th>8-10</th>
        <td>Python</td>
        <td>CA</td>
        <td>DE</td>
        <td>Python</td>
        <td>Python</td>
        <td>DE</td>
    </tr>
    <tr class = "bg-warning">
        <th>10-12</th>
        <td>CA</td>
        <td>Free slot</td>
        <td>Free slot</td>
        <td>Free slot</td>
        <td>Free slot</td>
        <td>FWAD</td>
    </tr>
    <tr class = "bg-danger">
        <th>12-1</th>
        <td>Lunch break</td>
        <td>Lunch break</td>
        <td>Lunch break</td>
        <td>Lunch break</td>
        <td>Lunch break</td>
        <td>Lunch break</td>
    </tr>
    <tr class = "bg-warning">
        <th>1-3</th>
        <td>Free slot</td>
        <td>Calculus</td>
        <td>Free slot</td>
        <td>CDS</td>
        <td>FWAD</td>
        <td>FWAD</td>
    </tr>
    <tr class = "bg-info">
        <th>3-5</th>
        <td>Calculus</td>
        <td>EDM</td>
        <td>Free slot</td>
        <td>Free slot</td>
        <td>Free slot</td>
        <td>EDM</td>
    </tr>
        </table>
   
        </centre>
</body>
</html>

```

## OUTPUT:
<img width="1920" height="1080" alt="Screenshot (39)" src="https://github.com/user-attachments/assets/d2e7c61f-60b2-44e1-9a59-62aa8d7227d6" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
