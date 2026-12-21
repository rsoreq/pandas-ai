FROM python:3.14@sha256:bc8edbf3f626229631e7e47125380d510ac0388948aba83a9bfa0da98d4452a8

LABEL image_name="pandasai-sandbox"

# Install required Python packages
RUN pip install pandas numpy matplotlib

# Set the working directory inside the container
WORKDIR /app

# Default command keeps the container running (useful for testing or debugging)
CMD ["sleep", "infinity"]
