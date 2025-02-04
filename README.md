# Django Docker Project Tutorial

## Install Docker and Docker Compose
> Windows, MacOS, or Linux  
* Install [Docker Desktop](https://www.docker.com/products/docker-desktop) or [Docker Engine](https://docs.docker.com/engine/install/).  
* Verify Docker installation:
   ```bash
   docker --version
   docker-compose --version
   ```

## Build and Run the Project
> PowerShell
* Build the Docker images without cache:
   ```bash
   docker-compose build --no-cache
   ```
* Start the containers in detached mode:
   ```bash
   docker-compose up -d
   ```

## Configure the virtual environment
> PowerShell
* Allow execute scripts to activate a virtual environment: `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`
* Install the virtual environment package: `python -m pip install virtualenv` o `py -m pip install virtualenv`
* Access the repository folder: `cd .\template_django\`
* Create a virtual environment: `python -m virtualenv venv` o `py -m virtualenv venv`
* Activate the virtual environment: `.\venv\Scripts\activate`
* Install the libraries required: `python -m pip install -r requirements.txt` o `py -m pip install -r requirements.txt`
* Install Auditlog Library: `python -m pip install django-auditlog` o `py -m pip install django-auditlog`

## How to Stop the App
> PowerShell
* Stop and remove containers:
   ```bash
   docker-compose down
   ```

   
* Access the repository folder: `cd .\template_django\`
* Activate the virtual environment: `.\venv\Scripts\activate`
* Run the app: `python manage.py runserver` o `py manage.py runserver`
* Deactivate the virtual environment: `deactivate`

## Database Configuration
> Dockerized PostgreSQL  
* The database is configured in `docker-compose.yml` with the following default environment variables loaded from `.env.dev`:  
   ```env
   POSTGRES_DB=your_database
   POSTGRES_USER=your_user
   POSTGRES_PASSWORD=your_password
   DATABASE_URL=postgres://your_user:your_password@db:5432/your_database
   ```

* To create and apply migrations:
   ```bash
   docker-compose exec web python manage.py makemigrations
   docker-compose exec web python manage.py migrate
   ```

## Create a Superuser
> PowerShell
* To create a superuser for the Django Admin Panel:
   ```bash
   docker-compose exec web python manage.py createsuperuser
   ```

## Environment Variables
Ensure your `.env.dev` file is properly configured with the following variables:
```env
DEBUG=True
SECRET_KEY=<your_secret_key>
DATABASE_URL=postgres://your_user:your_password@db:5432/your_database
```

## Access the Application
> Browser  
* Visit the application at:
   ```bash
   http://localhost:8001
   ```

## Project Configuration
> Django  
* Access the container shell for additional setup if needed:
   ```bash
   docker-compose exec web bash
   ```

* To install a new package:
   ```bash
   docker-compose exec web pip install <package_name>
   ```

* Add the installed package to `requirements.txt`:
   ```bash
   docker-compose exec web pip freeze > requirements.txt
   ```

## Troubleshooting
* If you encounter permission issues on Linux, use:
   ```bash
   sudo docker-compose up -d
   ```
* To view container logs:
   ```bash
   docker-compose logs -f
   ```
