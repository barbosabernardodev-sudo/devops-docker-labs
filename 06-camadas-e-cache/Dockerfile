FROM python:3.12-alpine
RUN apk add --no-cache curl 
COPY cpu_check.py /cpu_check.py
CMD ["python3", "/cpu_check.py"]
