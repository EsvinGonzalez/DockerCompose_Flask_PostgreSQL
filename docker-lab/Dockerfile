# Imagen base
FROM python:3.11-slim

# Directorio de trabajo
WORKDIR /app

# Copiar archivos
# Copiar archivos
COPY . .

# Mejorar pip y luego instalar dependencias sin cache para imágenes más pequeñas
RUN python -m pip install --upgrade pip setuptools wheel && \
	pip install --no-cache-dir -r requirements.txt

# Exponer puerto
EXPOSE 5000

# Comando por defecto
CMD ["python", "app.py"]
