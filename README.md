# Отчет

### lesson1
## Подготовка
![alt text](image.png)

## Локальный прогон — то, что CI будет делать за нас
![alt text](image-1.png)

## Trivy: сканируем образ и чиним
![alt text](image-2.png)
![alt text](image-5.png)

![alt text](image-3.png)

## Публикуем образ в GHCR
![alt text](image-4.png)

## Деплой
```
$ curl localhost:8083
{"service":"demo-app","version":"19c783a3781c453438fbd75fd8b87189fa1d562d"}
```

```
$ docker compose -f deploy/docker-compose.yml ps
NAME       IMAGE                                                  COMMAND                  SERVICE   CREATED         STATUS         PORTS
demo-app   localhost:8081/docker/viktorbzkl/pipeline-lab:latest   "python -m flask --a…"   app       4 minutes ago   Up 4 minutes   0.0.0.0:8083->8000/tcp
```