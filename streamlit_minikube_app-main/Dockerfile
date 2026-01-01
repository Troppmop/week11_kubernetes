FROM python:3.11-slim 

WORKDIR /usr/src

COPY . .

RUN pip install -r requirements.txt 

EXPOSE 8501

CMD ["streamlit", "run", "main.py", "--server.port", "8080", "--server.address=0.0.0.0"]


