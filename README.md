# Ex03 Time Table
## Date:01.12.2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<html>
<head>
<title>Slot Timetable</title>
</head>
<body>
<center>
<img src="/static/logo.png" height="100" width="540">
</center>
<br>
<table align="center" width="540" cellspacing="2" cellpadding="4" border="5" bgcolor="cyan">
<caption><b>SLOT TIME TABLE - ODD-JUNIOR (2026-2027)</b></caption>
<tr align="center">
<th bgcolor="yellow">Day/Time</th>
<th bgcolor="yellow">Monday</th>
<th bgcolor="yellow">Tuesday</th>
<th bgcolor="yellow">Wednesday</th>
<th bgcolor="yellow">Thursday</th>
<th bgcolor="yellow">Friday</th>
<th bgcolor="yellow">Saturday</th>
</tr>
<tr align="center">
<th bgcolor="yellow">8-10</th>
<td>FREE SLOT</td>
<td>PYTHON PROGRAMMING</td>
<td>PYTHON PROGRAMMING</td>
<td>DIGITAL ELECTRONICS</td>
<td>STATISTICS AND NUMERICAL METHODS</td>
<td>COMPUTER ARCHITECTURE</td>
</tr>
<tr align="center">
<th bgcolor="yellow">10-12</th>
<td>DIGITAL ELECTRONICS</td>
<td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
<td>FREE SLOT</td>
<td>STATISTICS AND NUMERICAL METHODS</td>
<td>FREE SLOT</td>
<td>ENGINEERING DESIGN AND MODELLING</td>
</tr>
<tr align="center">
<th bgcolor="yellow">12-1</th>
<td colspan="6">L U N C H</td>
</tr>
<tr align="center">
<th bgcolor="yellow">1-3</th>
<td>FREE SLOT</td>
<td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
<td>MENTOR MEET</td>
<td>ENGINEERING DESIGN AND MODELLING</td>
<td>FREE SLOT</td>
<td>FREE SLOT</td>
</tr>
<tr align="center">
<th bgcolor="yellow">3-5</th>
<td>PYTHON PROGRAMMING</td>
<td>FREE SLOT</td>
<td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
<td>FREE SLOT</td>
<td>COMPUTER ARCHITECTURE</td>
<td>FREE SLOT</td>
</tr>
</table>
<br>
<hr>
<table align="center" cellspacing="2" cellpadding="4" border="2">
<tr align="center">
<th>S. No.</th>
<th>Subject Code</th>
<th>Subject Name</th>
</tr>
<tr>
<td align="center">1.</td>
<td align="center">19AI301</td>
<td>PYTHON PROGRAMMING (PYTHON)</td>
</tr>
<tr>
<td align="center">2.</td>
<td align="center">19AI414</td>
<td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT (FWAD)</td>
</tr>
<tr>
<td align="center">3.</td>
<td align="center">19EE404</td>
<td>DIGITAL ELECTRONICS (DE)</td>
</tr>
<tr>
<td align="center">4.</td>
<td align="center">19MA211</td>
<td>STATISTICS AND NUMERICAL METHODS (SNM)</td>
</tr>
<tr>
<td align="center">5.</td>
<td align="center">19AI302</td>
<td>ENGINEERING DESIGN AND MODELLING (EDM)</td>
</tr>
<tr>
<td align="center">6.</td>
<td align="center">19CS305</td>
<td>COMPUTER ARCHITECTURE (CA)</td>
</tr>
<tr>
<td align="center">7.</td>
<td align="center">ECA-M</td>
<td>MENTOR MEET (ECA-M)</td>
</tr>
<tr>
<td align="center">8.</td>
<td align="center">22HS101</td>
<td>HERITAGE OF TAMILS (THU 6:18 PM - 6:19 PM)</td>
</tr>
</table>
</body>
</html>
```
## OUTPUT
![alt text](<Screenshot 2026-12-01 133934.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
