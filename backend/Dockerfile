FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /srv/backend
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app ./app
RUN useradd --system app && mkdir data && chown app data
USER app
EXPOSE 8000
CMD ["sh", "-c", "if [ \"$SEED_DEMO\" = \"true\" ]; then python -m app.bootstrap --demo; else python -m app.bootstrap --init-only; fi && exec uvicorn app.main:app --host 0.0.0.0 --port 8000"]
