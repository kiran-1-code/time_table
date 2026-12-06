# Ex04 Time Table
# Date: 25-11-2026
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
<!DOCTYPE html>
<html>
<head>
    <title>MY TIMETABLE</title>

    <style>
        body {
            font-family: "Ariel";
            background-color: white;
            text-align: center;
            
        }

        .logo {
            width: 80%;
            max-width: 650px;
            height: 85 px;
        }

        h2 {
            font-size: 18px;
            margin-top: 6px;
        }

        p {
            font-size: 14px;
            font-weight: bold;
        }

        table {
            width: 90%;
            
            margin: 5px;
            border: 2px solid crimson;
            border-collapse: collapse;
        }

        th {
            background-color: red;
            color: black;
            padding: 4px;
            border: 1px solid lightblue;
            font-size: 14px;
        }

        td {
            padding: 4px;
            border: 1px solid black;
            font-size: 14px;
        }

        .subject {
            background-color: blue;
            font-weight: bold;
        }

        .free {
            background-color: gold;
            font-weight: bold;
        }

        .lunch {
            background-color: orange;
            font-weight: bold;
            letter-spacing: 8px;
        }

        .details th {
            background-color: hotpink;
        }

        .details td {
            background-color: cornsilk;
        }

        .details td:nth-child(1),
        .details td:nth-child(2),
        .details td:nth-child(4) {
            text-align: center;
        }

    </style>
</head>

<body>

    <img src="college-header.png"
         class="logo"
         alt="Saveetha Engineering College" >

    <h2>SLOT TIME TABLE - KIRAN (26014662)</h2>

    <p>COMPUTER SCIENCE AND ENGINEERING</p>

    <br>

    <table>

        <tr>
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>

        <tr>
            <th>8-10</th>
            <td class="subject">Web App Dev</td>
            <td class="subject">Web App Dev</td>
            <td class="subject">Computer Arch.</td>
            <td class="subject">Python</td>
            <td class="subject">Career Dev.</td>
            <td class="subject">Python</td>
        </tr>

        <tr>
            <th>10-12</th>
            <td class="subject">Python</td>
            <td class="free">FREE SLOT</td>
            <td class="free">FREE SLOT</td>
            <td class="subject">Computer Arch.</td>
            <td class="free">FREE SLOT</td>
            <td class="free">FREE SLOT</td>
        </tr>

        <tr>
            <th>12-1</th>
            <td class="lunch" colspan="6">L U N C H</td>
        </tr>

        <tr>
            <th>1-3</th>
            <td class="subject">Software Eng.</td>
            <td class="subject">Calculus</td>
            <td class="free">FREE SLOT</td>
            <td class="subject">Software Eng.</td>
            <td class="free">FREE SLOT</td>
            <td class="subject">Web App Dev</td>
        </tr>

        <tr>
            <th>3-5</th>
            <td class="subject">Calculus</td>
            <td class="subject">EDM</td>
            <td class="free">FREE SLOT</td>
            <td class="free">FREE SLOT</td>
            <td class="free">FREE SLOT</td>
            <td class="subject">EDM</td>
        </tr>

    </table>

    <br><br>

    <h2>SUBJECT DETAILS</h2>

    <table class="details">

        <tr>
            <th>S.No</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
            <th>Credits</th>
        </tr>

        <tr>
            <td>1</td>
            <td>19AI301</td>
            <td>Python Programming</td>
            <td>3</td>
        </tr>

        <tr>
            <td>2</td>
            <td>19AI414</td>
            <td>Web Application Development</td>
            <td>5</td>
        </tr>

        <tr>
            <td>3</td>
            <td>19CS408</td>
            <td>Software Engineering</td>
            <td>4</td>
        </tr>

        <tr>
            <td>4</td>
            <td>19EY708</td>
            <td>Career Development</td>
            <td>1</td>
        </tr>

        <tr>
            <td>5</td>
            <td>19MA201</td>
            <td>Calculus and Matrix</td>
            <td>4</td>
        </tr>

        <tr>
            <td>6</td>
            <td>19CS305</td>
            <td>Computer Architecture</td>
            <td>3</td>
        </tr>

        <tr>
            <td>7</td>
            <td>19AI302</td>
            <td>Engineering Design and Modelling</td>
            <td>3</td>
        </tr>

    </table>

    <br><br>

</body>
</html>

```
# OUTPUT
<img width="700" height="500" alt="ex4o" src="https://github.com/user-attachments/assets/4c8c725e-0cde-4e43-832e-8ef034d12e09" />

# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
