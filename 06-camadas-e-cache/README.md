# Lab 06 — Camadas e Cache no Docker + Script Python

Empacotei um script Python simples de alerta de CPU (`if/else`) dentro de um container baseado em `python:3.12-alpine` para ver na prática como funcionam as camadas (*layers*) e o cache de build do Docker.

## O que eu aprendi
- Cada instrução do `Dockerfile` cria uma camada na imagem.
- Colocar etapas que mudam pouco (`RUN`) antes do código (`COPY`) faz o Docker reaproveitar o cache ao rebuildar.
- `docker history` mostra todas as camadas, o tamanho e quando cada uma foi criada.

## Comandos usados
```bash
docker build -t cache-lab .
docker run --rm -it cache-lab
docker build --progress=plain -t cache-lab .
docker history cache-lab