# wisecow_git
cd wisecow
nano Dockerfile
# Base image
FROM python:3.9-slim

# Working directory
WORKDIR /app

# Copy dependency list and install
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy the application code
COPY . .

# Expose port
EXPOSE 4499

# Run the application
CMD ["python", "app.py"]


