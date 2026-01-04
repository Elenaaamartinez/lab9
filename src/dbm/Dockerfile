FROM python:3.12-slim

WORKDIR /dbm

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["flask", "run", "--host=0.0.0.0", "--port=5000", "--cert=/run/secrets/dbm_cert", "--key=/run/secrets/dbm_key"]
