FROM python:3.11-slim

WORKDIR /app

# Install dependencies
RUN pip install --no-cache-dir flask

# Copy the Flask app into the image
COPY app.py .

# Default log path (can be overridden with LOG_PATH env)
ENV LOG_PATH=/logs

# Make sure /logs exists inside the container
RUN mkdir -p /logs

EXPOSE 5000

CMD ["python", "app.py"]
