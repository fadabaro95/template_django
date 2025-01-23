# pull official base image
FROM python:3.11.4-slim-buster

# set work directory
WORKDIR /usr/src/app

# set environment variables
ENV PYTHONDONTWRITEBYTECODE 1
ENV PYTHONUNBUFFERED 1

# install dependencies
RUN pip install --upgrade pip
COPY ./requirements.txt .
RUN pip install -r requirements.txt

# Copy project files
COPY . .

# Expone el puerto 8001 para Django
EXPOSE 8000

# Comando por defecto para ejecutar el contenedor
# CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]