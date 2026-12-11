# Отчет

## lesson1
### Подготовка
![alt text](image.png)

### Локальный прогон — то, что CI будет делать за нас
![alt text](image-1.png)

### Trivy: сканируем образ и чиним
![alt text](image-2.png)
![alt text](image-5.png)

![alt text](image-3.png)

### Публикуем образ в GHCR
![alt text](image-4.png)

### Деплой
```bash
$ curl localhost:8083
{"service":"demo-app","version":"19c783a3781c453438fbd75fd8b87189fa1d562d"}
```

```bash
$ docker compose -f deploy/docker-compose.yml ps
NAME       IMAGE                                                  COMMAND                  SERVICE   CREATED         STATUS         PORTS
demo-app   localhost:8081/docker/viktorbzkl/pipeline-lab:latest   "python -m flask --a…"   app       4 minutes ago   Up 4 minutes   0.0.0.0:8083->8000/tcp
```

## lesson2
### task01-cache

```yml
          cache: pip
          cache-dependency-path: app/requirements-dev.txt
...

      - uses: docker/setup-buildx-action@v3

      - name: Build image
        uses: docker/build-push-action@v6
        with:
          context: app
          load: true
          build-args: APP_VERSION=${{ github.sha }}
          tags: ghcr.io/viktorbzkl/pipeline-lab:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

![alt text](image-6.png)
![alt text](image-7.png)

### task02-tag-version
```yml
      - name: Docker metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/viktorbzkl/pipeline-lab
          tags: |
            type=sha
            type=semver,pattern={{version}}
            type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}
```

![alt text](image-8.png)

```bash
$ curl localhost:8083
{"service":"demo-app","version":"0.1.1"}
```