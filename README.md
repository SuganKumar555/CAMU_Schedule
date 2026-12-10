# Ex08 CAMU Schedule using Bootstrap
## Date:8-12-2026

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
        <title>my website</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        <h1>
            SuganKumar (26017521)

        </h1>
        <table class="table table-dark table-striped">
            <tr>
                <th>time and days</th>
                <th>8:00-9:30</th>
                <th>9:45-11:14</th>
                <th>11:30-12:15</th>
                <th>12:15-1:00</th>
                <th>1:15-2:45</th>
                <th>3:00-4:30</th>
            </tr>
            <tr>
                <th>monday</th>
                <td> Fundamentals of cryptocurrency</td>
                <td>web application</td>
                <td > mentor meet</td>
                <td> python program</td>
                <td colspan="3" align="center">-</td>
            </tr>
            <tr>
                <th>tuesday</th>
                <td>python program</td>
                <td align="center">-</td>
                <td>mentor meet</td>
                <td> web application </td>
                
            </tr>
            <tr>
                <th>Wednesday</th>
                <td>web application</td>
                <td align="center">-</td>
                <td  > mentor meet </td>
                <td colspan="2" align="center">-</td>
                <td>calculus and matrix </td>
            </tr>
            <tr>
                <th>Thursday</th>
                <td align="center">-</td>
                <td>Fundamentals of cryptocurrency</td>
                <td colspan="2" align="center">-</td>
                <td>calculus and matrix</td>
                <td>digital electronics</td>
            </tr>
            <tr>
                <th>Friday</th>
                <td>python program</td>
                <td align="center">-</td>
                <td>mentor meet</td>
                <td colspan="2" align="center">-</td>
                <td>computer architecture</td>
            </tr>
            <tr>
                <th>Saturday</th>
                <td>computer architecture</td>
                <td>career development skill</td>
                <td>mentor meet</td>
                <td align="center">-</td>
                <td>digital electronics</td>
                
            </tr>

        </table>
        <table class="table table-dark table-hover table-striped">
            <tr>
                <th >S.NO</th>
                <th >Subject code</th>
                <th >subject</th>
            </tr>
            <tr>
                <th >1</th>
                <td>26ODJ148</td>
                <td>Fundamentals of web application</td>
            </tr>
            <tr>
                <th>2</th>
                <td>19CS305</td>
                <td>computer architecture</td>
            </tr>
            <tr>
                <th >3</th>
                <td>19CS547</td>
                <td>matrix and calcus</td>
            </tr>
            <tr>
                <th>4</th>
                <td>19AI301</td>
                <td>python program</td>
            </tr>
            <tr>
                <th>5</th>
                <td>19EY708</td>
                <td>career development skill</td>
            </tr>
            <tr>
                <th>6</th>
                <td>12CS547</td>
                <td>Fundamentals of cryptocurrency</td>
            </tr>
            <tr>
                <th>7</th>
                <td>19EE404</td>
                <td>digital electronics</td>
            </tr>
        </table>
    </body>
</html>
```
## OUTPUT:
![alt text](<Screenshot (25).png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
