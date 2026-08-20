# Práctica Final DevOps

Proyecto realizado para la práctica final de DevOps del ITLA.

## Descripción

Aplicación web sencilla desarrollada con Flask que muestra un mensaje de "Hola Mundo". El proyecto implementa buenas prácticas de DevOps incluyendo:

- Control de versiones con Git y GitHub
- Pruebas unitarias con Pytest
- Contenerización con Docker
- Integración Continua y Entrega Continua (CI/CD) con GitHub Actions
- Publicación de imágenes en Docker Hub
- Despliegue automático en Render

## Tecnologías utilizadas

- Python
- Flask
- Pytest
- Docker
- GitHub Actions
- Docker Hub
- Render

## Ejecutar localmente

### Instalar dependencias

```bash
pip install -r requirements.txt
```

### Ejecutar aplicación

```bash
python app.py
```

La aplicación estará disponible en:

```text
http://localhost:5000
```

## Ejecutar pruebas

```bash
python -m pytest
```

## Construir imagen Docker

```bash
docker build -t devops-final .
```

## Ejecutar contenedor Docker

```bash
docker run -p 5000:5000 devops-final
```

## CI/CD

El pipeline de GitHub Actions realiza automáticamente:

1. Instalación de dependencias.
2. Ejecución de pruebas unitarias.
3. Construcción de imagen Docker.
4. Publicación de imagen en Docker Hub.
5. Despliegue automático en Render.

## Repositorio

https://github.com/DanelyP225/practica-final-devops

## Docker Hub

https://hub.docker.com/repository/docker/danelyp225/practica-final-devops/general

## Aplicación en Producción

https://practica-final-devops-0cvq.onrender.com

## Autor

Danely Pamela 2025-1214
