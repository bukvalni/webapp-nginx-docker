FROM python:3.11-slim



WORKDIR /app



RUN useradd -m appuser

USER appuser



COPY --chown=appuser:appuser app.py .



EXPOSE 8080



CMD ["python", "app.py"]
