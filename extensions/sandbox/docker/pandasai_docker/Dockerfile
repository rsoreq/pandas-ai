FROM python:3.14@sha256:c25aa1372d901c84c14910f71760d29ba9feb091502e95ef6a83026257694c93

LABEL image_name="pandasai-sandbox"

# Install required Python packages
RUN pip install pandas numpy matplotlib

# Set the working directory inside the container
WORKDIR /app

# Default command keeps the container running (useful for testing or debugging)
CMD ["sleep", "infinity"]
