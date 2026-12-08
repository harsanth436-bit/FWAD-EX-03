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
Add_Students.html
```
<html>
<head>
    <title>Add Student</title>
</head>
<body>
    <h2>Add Student</h2>

    <form method="POST">
        {% csrf_token %}
        {{ form.as_p }}

        <input type="submit" value="Save">
    </form>

    <a href="/">Back</a>
</body>
</html>```

Students list.html
```
<html>
<head>
    <title>Add Student</title>
</head>
<body>
    <h2>Add Student</h2>

    <form method="POST">
        {% csrf_token %}
        {{ form.as_p }}

        <input type="submit" value="Save">
    </form>

    <a href="/">Back</a>
</body>
</html>```

Update students.html
```
<html>
<head>
    <title>Update Student</title>
</head>
<body>
    <h2>Update Student</h2>

    <form method="POST">
        {% csrf_token %}
        {{ form.as_p }}

        <input type="submit" value="Update">
    </form>

    <a href="/">Back</a>
</body>
</html>```

delete students.html
```
<html>
<head>
    <title>Delete Student</title>
</head>
<body>
    <h2>Delete Student</h2>

    <p>Are you sure you want to delete {{ student.name }}?</p>

    <form method="POST">
        {% csrf_token %}

        <input type="submit" value="Yes, Delete">
    </form>

    <a href="/">Cancel</a>
</body>
</html>```
OUTPUT
<img width="1078" height="816" alt="Screenshot 2026-12-08 200646" src="https://github.com/user-attachments/assets/9e230310-5afa-4cb5-9d96-2b928ef14810" />
<img width="1120" height="890" alt="Screenshot 2026-12-08 201356" src="https://github.com/user-attachments/assets/f6e6bcf9-4874-4a84-a6a7-4a1da91dcb81" />

RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.

