EX-02  ORM Web Application
AIM

To develop a Django Application to store and retrieve data from a Course Registration Database using ORM.

DESIGN STEPS

STEP 1:
Clone the problem from GitHub

STEP 2:
Create a new app in Django project

STEP 3:
Enter the code for admin.py and models.py

STEP 4:
Detect changes and create migration files that describe how to modify the database schema

STEP 5:
Execute the migration files and update the database schema to match your Django models

STEP 6:
Create a superuser with full access rights to all models and data through the admin interface.

STEP 7:
Apply the migration files of the created app to the database

STEP 8:
Execute Django admin using localhost and create details for 10 entries

PROGRAM:

models.py
```
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    register_number = models.IntegerField(unique=True)
    department = models.CharField(max_length=50)
    course = models.CharField(max_length=100)
    email = models.EmailField()

    def __str__(self):
        return self.name
```
admin.py
```
from django.contrib import admin
from .models import Student
admin.site.register(Student)
```
settings.py
```

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'courses'
]
```



OUTPUT:
<img width="1875" height="992" alt="Screenshot 2026-12-11 161003" src="https://github.com/user-attachments/assets/a14456df-0cb9-4a53-8ef7-ea0a32c2d048" />

<img width="1727" height="976" alt="Screenshot 2026-12-11 160239" src="https://github.com/user-attachments/assets/0379a086-d9d7-43d3-bb7f-f3c9a07ade33" />




RESULT

Thus, the program for creating a Course Registration Database  using ORM has been executed successfully.
