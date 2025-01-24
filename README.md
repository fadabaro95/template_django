# Django project code a CRM app tutorial

## Install Python and update PIP
> PowerShell
* Install [Python 3.12.0](https://www.python.org/downloads/release/python-3120/)
* Check Python version: `python --version` o `py --version`
* Install and upgrade PIP: `python -m pip install --upgrade pip` o `py -m pip install --upgrade pip`

## Configure the virtual environment
> PowerShell
* Allow execute scripts to activate a virtual environment: `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`
* Install the virtual environment package: `python -m pip install virtualenv` o `py -m pip install virtualenv`
* Access the repository folder: `cd .\physical-asset-manager\`
* Create a virtual environment: `python -m virtualenv venv` o `py -m virtualenv venv`
* Activate the virtual environment: `.\venv\Scripts\activate`
* Install the libraries required: `python -m pip install -r requirements.txt` o `py -m pip install -r requirements.txt`
* Install Auditlog Library: `python -m pip install django-auditlog` o `py -m pip install django-auditlog`
* Apply changes to CSS files: `python manage.py collectstatic` o `py manage.py collectstatic`

## How to run the app
> PowerShell
* Access the repository folder: `cd .\physical-asset-manager\`
* Activate the virtual environment: `.\venv\Scripts\activate`
* Run the app: `python manage.py runserver` o `py manage.py runserver`
* Deactivate the virtual environment: `deactivate`

## Configure PostgreSQL Database
> Windows
* Go to the link and install PostgreSQL: 
[PostgreSQL Downloads](https://www.postgresql.org/download/)
* (Optional) You may want to install PgAdmin for easier database management. Download it [here](https://www.pgadmin.org/download/).
* Make sure the PostgreSQL bin directory is in your System Path. For example, if PostgreSQL is installed in `C:\Program Files\PostgreSQL\14\`, add this path:
`C:\Program Files\PostgreSQL\14\bin`
* Verify the configuration by opening CMD and typing:
`psql --version`

## Project Configuration
* Create a new Django project:
```bash
django-admin startproject dcrm
```
* Change directory to the new project:
```bash
cd dcrm
```
* Create a new Django app:
```bash
python manage.py startapp website
```
* In `settings.py`, add `'website',` to `INSTALLED_APPS`:
```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'website',
]
```
* In `settings.py`, edit `DATABASES` to use PostgreSQL:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'your_database_name',  // replace with your database name
        'USER': 'your_user',            // replace with your database user
        'PASSWORD': 'your_password',    // replace with your database password
        'HOST': 'your_neon_host',       // replace with your Neon database host
        'PORT': '5432',                  // default PostgreSQL port
    }
}
```
* Create the database in your PostgreSQL server:
```sql
CREATE DATABASE your_database_name;  // Replace with your database name
```
* Run the migrations:
```bash
python manage.py migrate  # o py manage.py migrate
```
* Create a superuser for the Django admin:
```bash
python manage.py createsuperuser  # o py.manage.py createsuperuser
```
* For import Data
pip install pandas openpyxl
