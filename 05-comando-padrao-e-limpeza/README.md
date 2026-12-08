# devops-docker-labs
Practical labs, Dockerfiles, and container orchestration exercises built during my DevOps training path.
# Lab 05 - Comando padrão da imagem e limpeza de containers

## Objetivo
Entender o que é o comando padrão de uma imagem e como manter o Docker limpo.

## 1. Comando padrão (CMD)
O que vem depois do nome da imagem é o comando que roda dentro do container.
A imagem `ubuntu` já tem o `bash` como padrão, então os dois fazem a mesma coisa:

```bash
docker run -it ubuntu
docker run -it ubuntu bash
```

## 2. Substituindo o comando padrão
Quando passo um comando, ele substitui o padrão. O container roda, mostra o resultado e termina:

```bash
docker run --rm ubuntu ls /
docker run --rm ubuntu cat /etc/os-release
```

## 3. Limpeza
```bash
# apaga o container sozinho quando eu saio
docker run -it --rm --name lab ubuntu bash

# lista todos os containers, inclusive os parados
docker ps -a

# apaga todos os containers parados
docker container prune
```

## O que aprendi
- Toda imagem tem um comando padrão, e posso trocar ele no `docker run`.
- Na imagem `nginx`, rodar com `bash` abre o terminal em vez de ligar o servidor.
- O `--rm` evita acumular containers parados.
- O `prune` apaga só containers parados: as imagens continuam.