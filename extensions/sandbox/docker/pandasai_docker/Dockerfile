FROM python:3.14@sha256:6e0ded1be251c2867fe9707635a10ba2ea53a32b34f54a5dbb5abfd173309803

LABEL image_name="pandasai-sandbox"

# Install required Python packages
RUN pip install pandas numpy matplotlib

# Set the working directory inside the container
WORKDIR /app

# Default command keeps the container running (useful for testing or debugging)
CMD ["sleep", "infinity"]
