FROM python:3.10
WORKDIR /app
COPY . .
RUN pip install django djangorestframework gunicorn psycopg2-binary
CMD ["gunicorn", "elearn.wsgi"]
