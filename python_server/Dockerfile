FROM python:3.11@sha256:9010122cb0a15ed55fab6548a82cf932e8b1d6b9cc5f6815310330e80ead9fef

WORKDIR /app
COPY requirements.txt ./
COPY src/ ./src

RUN pip install -r requirements.txt

COPY quotes.txt ./quotes.txt
COPY quotes.txt ./src/quotes.txt
COPY start.sh ./

EXPOSE 8002

CMD ["./start.sh"]
