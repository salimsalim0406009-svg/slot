# Ex02 Time Table
## Date:

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM

<html>
    <head>
        <title>project</title>
    </head>
    <body>
        <h2>MOHAMED SALIM (26018196)</h2>
        
        <table bgcolor="RED" border="5px" align="center" height="30%" width="70%">
            <caption align="center">MY TIMETABLE _MOHAMED SALIM (26018196)</caption>
            <tr bgcolor="blue">
                <th>Day/Time</th>
                <th>MON</th>
                <th>TUE</th>
                <th>WED</th>
                <th>THU</th>
                <th>FRI</th>
            </tr>
            <tr>
                <th bgcolor="blue">8-9.30</th>
                <td>CA</td>
                <td>PYTHON</td>
                <td>PYTHON</td>
                <td>EDM</td>
                <td>EDM</td>
                <td>FREE</td>

            </tr>
            <tr>
                <th bgcolor="blue">9.45-11.15</th>
                <td>BEEE</td>
                <td>GERMAN</td>
                <td>FREE</td>
                <td>JAPANESE</td>
                <td>FREE</td>
                <td>FREE</td>
            </tr>
            <tr>
                <th bgcolor="blue">12-1</th>
                <td colspan="5">LUNCH</td>
            </tr>
            <tr>
                <th bgcolor="blue">1-2.45</th>
                <td colspan="2">FREE</td>
                <td>FREE</td>
                <td>FWAD</td>
                <td>FREE</td>

            </tr>
            <tr>
                <th bgcolor="blue">3-4.30</th>
                <td colspan="2">FREE </td>
                <td>PYTHON</td>
                <td>FREE</td>
                <td>FWAD</td>
            </tr>
        </table>
        <table  border="5px" align="center" height="30%" width="70%">
            <tr>
                <th>S.NO</th>
                <td>Subject name</td>
            </tr>
             <tr>
                <th>1</th>
                <td>FWAD</td>
            </tr>
            <tr>
                <th>2</th>
                <td>PY</td>
            </tr>
              <tr>
                <th>3</th>
                <td>CA</td>
            </tr>
             <tr>
                <th>4</th>
               <td>JAPANESE</td>
            </tr>
             <tr>
                <th>5</th>
                <td>EDM</td>
            </tr>
            <tr>
                <th>6</th>
                <td>BEEE</td>
            </tr>
            <tr>
                <th>7</th>
                <td>GERMAN</td>
            </tr>


     

        </table>


    </body>
</html>



## OUTPUT
<img width="1286" height="747" alt="image" src="https://github.com/user-attachments/assets/242ec3ab-9a27-45af-aa58-85e293253d28" />



## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
