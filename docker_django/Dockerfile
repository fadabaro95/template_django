# Usar una imagen base de Python
FROM python:3.11.4-slim-buster

# Establecer el directorio de trabajo dentro del contenedor
WORKDIR /usr/src/app

# Evitar la creación de archivos .pyc y desactivar el buffering de Python
ENV PYTHONDONTWRITEBYTECODE 1
ENV PYTHONUNBUFFERED 1

# Variable de entorno para activar modulo2
ENV APP_ACTIVO=true
ENV MODULO2_ACTIVO=false

# Actualizar pip e instalar las dependencias
RUN pip install --upgrade pip
COPY ./requirements.txt .
RUN pip install -r requirements.txt

# Copiar el proyecto al contenedor
COPY . .

# Exponer el puerto 8000 (puerto por defecto de Django)
EXPOSE 8000

# Comando para ejecutar el servidor de desarrollo de Django
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]