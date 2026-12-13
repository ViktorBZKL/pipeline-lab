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
Второй прогон быстрее из-за кэширования.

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

### task03-trivyignore
Что общего у большинства этих находок и почему «починить их все» прямо сейчас невозможно?
Их нельзя починить прямо сейчас, потому что колонка Fixed Version пустая, а это значит, что нет версии пакетов, в которой эти уязвимости были исправлены.

![alt text](image-9.png)

После фильтрации осталась CVE-2025-47273 в setuptools. Для решения был обновлен Dockerfile:
```dockerfile
RUN python -m pip install --no-cache-dir --upgrade "setuptools>=78.1.1"
RUN python -m pip uninstall -y pip
```

### task04-broken-pipeline
Был лишний отступ на 26 строке -> отступ исправлен
В верхнем регистре был написан образ -> перевел в нижний
Не было входа в GHCR -> вход добавлен

![alt text](image-10.png)

### task05-smoke-test
```yml
  smoke:
    needs: docker
    runs-on: ubuntu-latest
    env:
      IMAGE: ghcr.io/viktorbzkl/pipeline-lab:${{ github.sha }}
      EXPECTED_VERSION: ${{ needs.docker.outputs.app-version }}
    steps:
      - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Pull image
        run: docker pull "$IMAGE"

      - name: Start container
        id: start
        run: docker run -d --name smoke-app -p 8000:8000 "$IMAGE"

      - name: Check health
        run: |
          curl --fail --show-error --silent \
            --retry 10 --retry-delay 2 --retry-all-errors \
            --connect-timeout 2 --max-time 5 \
            http://localhost:8000/health

      - name: Check application version
        run: |
          curl --fail --show-error --silent --max-time 5 \
            http://localhost:8000/ > response.json
          cat response.json
          python - <<'PY'
          import json
          import os

          with open("response.json") as response:
              actual = json.load(response)["version"]
          expected = os.environ["EXPECTED_VERSION"]
          if actual != expected:
              raise SystemExit(f"Version mismatch: expected {expected!r}, got {actual!r}")
          PY

      - name: Show container logs
        if: ${{ failure() && steps.start.outcome == 'success' }}
        run: docker logs smoke-app

      - name: Remove container
        if: ${{ always() && steps.start.outcome == 'success' }}
        run: docker rm -f smoke-app
```

![alt text](image-11.png)

![alt text](image-12.png)

### task06-promotion
```bash
$ jf rt docker-promote pipeline-lab docker-staging-local docker-release-local --source-tag=latest --target-tag=0.1.2 --copy=true --server-id=pipeline-local
19:38:20 [Info] Promoted image pipeline-lab to: docker-release-local repository.
$ jf rt s "docker-release-local/pipeline-lab/" --server-id=pipeline-local
19:48:21 [Info] Searching artifacts...
19:48:21 [Info] Found 12 artifacts.
[
  {
    "path": "docker-release-local/pipeline-lab/0.1.2/sha256__ec0b022ca93c64d3d905fd96ecf6ae85f9820fd5c50f8ac7a582e9fe006a0f4f",
    "type": "file",
    "size": 844,
    "created": "2026-12-12T16:34:01.789Z",
    "modified": "2026-12-12T16:22:36.000Z",
    "sha1": "a15030073e5d0fbc7cd8d0d7dc623ee525fbd215",
    "sha256": "ec0b022ca93c64d3d905fd96ecf6ae85f9820fd5c50f8ac7a582e9fe006a0f4f",
    "md5": "a1e9fc7c06b2fe9e61211dad08255068",
    "props": {
      "sha256": [
        "ec0b022ca93c64d3d905fd96ecf6ae85f9820fd5c50f8ac7a582e9fe006a0f4f"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.2/sha256__b43c19c7f194aa4f2172df9b8e2ddad02525a090b360db87560a09eff928237f",
    "type": "file",
    "size": 93,
    "created": "2026-12-11T16:27:30.614Z",
    "modified": "2026-12-11T15:46:07.000Z",
    "sha1": "d165f70464236e2026cdb1beb358f19fa3959677",
    "sha256": "b43c19c7f194aa4f2172df9b8e2ddad02525a090b360db87560a09eff928237f",
    "md5": "cb1ebe94ebcf94acb6dbb4fd42b1be72",
    "props": {
      "sha256": [
        "b43c19c7f194aa4f2172df9b8e2ddad02525a090b360db87560a09eff928237f"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.2/sha256__a5a6967a7392ae8d5500840a564c0e9d837dbb947b0ec6e5e3add1632168a609",
    "type": "file",
    "size": 18906212,
    "created": "2026-12-11T15:22:58.439Z",
    "modified": "2026-12-08T23:09:28.000Z",
    "sha1": "7123e081d85f0e0515d4c44f4c364fa69ad00dc5",
    "sha256": "a5a6967a7392ae8d5500840a564c0e9d837dbb947b0ec6e5e3add1632168a609",
    "md5": "9b9473928aa367ffe6c3fa7d09bf84c2",
    "props": {
      "sha256": [
        "a5a6967a7392ae8d5500840a564c0e9d837dbb947b0ec6e5e3add1632168a609"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.2/sha256__fbad06553ea45f4dfc271051c64bbb56649f6102dac28054135077f661ab1234",
    "type": "file",
    "size": 4266345,
    "created": "2026-12-11T15:22:58.357Z",
    "modified": "2026-12-08T23:09:28.000Z",
    "sha1": "692b003f1373793e7bda8e725ed4eaa896b01a4a",
    "sha256": "fbad06553ea45f4dfc271051c64bbb56649f6102dac28054135077f661ab1234",
    "md5": "67d7ea24ab26deac3e70eda87889a478",
    "props": {
      "sha256": [
        "fbad06553ea45f4dfc271051c64bbb56649f6102dac28054135077f661ab1234"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.2/sha256__d41ad596111c00f4f1f0e8dcdb07f06807a6b31675f5280ab2e735581e2129be",
    "type": "file",
    "size": 3295,
    "created": "2026-12-12T16:34:01.789Z",
    "modified": "2026-12-12T15:25:18.000Z",
    "sha1": "3eeb195f6a012c14950455e5a449cb2bc5700506",
    "sha256": "d41ad596111c00f4f1f0e8dcdb07f06807a6b31675f5280ab2e735581e2129be",
    "md5": "b493cb1d16446c54db73fe482486ab36",
    "props": {
      "sha256": [
        "d41ad596111c00f4f1f0e8dcdb07f06807a6b31675f5280ab2e735581e2129be"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.2/sha256__1e4598cf7a0ed596d902d1cb70203c7c4798556b00d461fdcc54fcb3db4501a6",
    "type": "file",
    "size": 2042209,
    "created": "2026-12-12T16:34:01.819Z",
    "modified": "2026-12-12T15:25:18.000Z",
    "sha1": "432f8abd50c2853e61c24ed2ee9377561f4ea1b8",
    "sha256": "1e4598cf7a0ed596d902d1cb70203c7c4798556b00d461fdcc54fcb3db4501a6",
    "md5": "d197430b821a8046b2d3d1ddc3a7fa91",
    "props": {
      "sha256": [
        "1e4598cf7a0ed596d902d1cb70203c7c4798556b00d461fdcc54fcb3db4501a6"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.2/sha256__7d3c85016002efafcfa6268bd43dc3e47ba9d85249a70a8a4de75b8e0011b22e",
    "type": "file",
    "size": 158,
    "created": "2026-12-11T16:27:30.664Z",
    "modified": "2026-12-11T15:46:37.000Z",
    "sha1": "b49e70ffb52209aa68c20cf050ec5a9dc6e788cb",
    "sha256": "7d3c85016002efafcfa6268bd43dc3e47ba9d85249a70a8a4de75b8e0011b22e",
    "md5": "a93438ef8802d9b6582aeed72283d059",
    "props": {
      "sha256": [
        "7d3c85016002efafcfa6268bd43dc3e47ba9d85249a70a8a4de75b8e0011b22e"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.2/manifest.json",
    "type": "file",
    "size": 2409,
    "created": "2026-12-12T16:35:02.736Z",
    "modified": "2026-12-12T16:35:02.736Z",
    "sha1": "744576677b26564e45495e4b352b0821e794d4fc",
    "sha256": "1af9b0a0b72859a6476e43cce353a62292585a5552873df0072d705a247eabe1",
    "md5": "8e38e260b51274c80eaa08781c73d9fa",
    "props": {
      "artifactory.content-type": [
        "application/vnd.docker.distribution.manifest.v2+json"
      ],
      "docker.architecture": [
        "amd64"
      ],
      "docker.config.media.type": [
        "application/vnd.docker.container.image.v1+json"
      ],
      "docker.manifest": [
        "0.1.2"
      ],
      "docker.manifest.digest": [
        "sha256:1af9b0a0b72859a6476e43cce353a62292585a5552873df0072d705a247eabe1"
      ],
      "docker.manifest.type": [
        "application/vnd.docker.distribution.manifest.v2+json"
      ],
      "docker.os": [
        "linux"
      ],
      "docker.repoName": [
        "pipeline-lab"
      ],
      "oci.artifact.type": [
        "application/vnd.docker.container.image.v1+json"
      ],
      "sha256": [
        "1af9b0a0b72859a6476e43cce353a62292585a5552873df0072d705a247eabe1"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.2/sha256__d435e5f1e097c2f0194b26241d1224c6b06b391bc498d3da866f1b3e18286143",
    "type": "file",
    "size": 5568166,
    "created": "2026-12-11T16:27:30.714Z",
    "modified": "2026-12-11T15:46:37.000Z",
    "sha1": "f1f4501c4b482630e1325c3cef30923c2fa126a7",
    "sha256": "d435e5f1e097c2f0194b26241d1224c6b06b391bc498d3da866f1b3e18286143",
    "md5": "6fa1f49c66d34bbfec5ef0ab724cf8cc",
    "props": {
      "sha256": [
        "d435e5f1e097c2f0194b26241d1224c6b06b391bc498d3da866f1b3e18286143"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.2/sha256__14026ed602b2963fa2c22b541d3afffb5e508d0167ffbb2561c591928411512e",
    "type": "file",
    "size": 7279,
    "created": "2026-12-12T16:34:01.789Z",
    "modified": "2026-12-12T16:22:36.000Z",
    "sha1": "0cc76309e61f0214584602809011c95b6ae53575",
    "sha256": "14026ed602b2963fa2c22b541d3afffb5e508d0167ffbb2561c591928411512e",
    "md5": "9e48f64eddca831bab2e4a84a4c1f3f2",
    "props": {
      "sha256": [
        "14026ed602b2963fa2c22b541d3afffb5e508d0167ffbb2561c591928411512e"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.2/sha256__7e02df976815715a223d4d96b514a84beebefa63dbc5a4c0aea364a85e0b8ed4",
    "type": "file",
    "size": 248,
    "created": "2026-12-11T15:22:58.439Z",
    "modified": "2026-12-08T23:09:28.000Z",
    "sha1": "fb81428b688c92f413c7871784230f3e88244dbf",
    "sha256": "7e02df976815715a223d4d96b514a84beebefa63dbc5a4c0aea364a85e0b8ed4",
    "md5": "bd181dd8cf2e1a2fc368174d0136fec1",
    "props": {
      "sha256": [
        "7e02df976815715a223d4d96b514a84beebefa63dbc5a4c0aea364a85e0b8ed4"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.2/sha256__83a14706aa6dc5a1958140b7c111f1132c1a7a878582f851dee1e6d03c8674f0",
    "type": "file",
    "size": 30847889,
    "created": "2026-12-12T16:34:58.624Z",
    "modified": "2026-12-12T16:34:58.624Z",
    "sha1": "ec2a6022f527afacefb7280c756841a1ebda54d1",
    "sha256": "83a14706aa6dc5a1958140b7c111f1132c1a7a878582f851dee1e6d03c8674f0",
    "md5": "6576561008d70e80da5743b05cd1864c",
    "props": {
      "sha256": [
        "83a14706aa6dc5a1958140b7c111f1132c1a7a878582f851dee1e6d03c8674f0"
      ]
    }
  }
]
```

```yml
services:
  app:
    image: localhost:8081/docker-release-local/pipeline-lab:0.1.2
    container_name: demo-app
    ports:
      - "8083:8000"
    restart: unless-stopped
```

Чем promotion отличается от простого `docker push` сразу в release? Что мы выигрываем?
Promotion переносит уже готовую сборку в release. Это позволяет выпускать тот же артефакт, который прошёл проверки, и отделять тестовые образы от разрешённых к деплою. Выигрываем время.

### task07-rollback
```bash
$ curl http://localhost:8083/
{"message":"New release","service":"demo-app","version":"0.2.2"}

$ docker compose -f deploy/docker-compose.yml pull
$ docker compose -f deploy/docker-compose.yml up -d

$ curl http://localhost:8083/
{"service":"demo-app","version":"0.2.0"}
```

Сколько времени занял откат по сравнению с выпуском новой версии?
Это произошло за несколько секунд, около 15. Произошло быстрее из-за использования готового образа.

Что было бы, если бы образы не хранились в реестре, а собирались на сервере при деплое?
Для отката пришлось бы заново собирать старую версию, что увеличило бы время восстановления.

Почему тег `latest` для отката не подходит, а тег-хэш или семвер — подходит?
`latest` постоянно обновляется и не указывает на конкретную предыдущую версию. Тег-хэш или семвер позволяет выбрать нужный релиз.

### task08-full-cycle
![alt text](image-13.png)

Вместо `.trivyignore` был исправлен `Dockerfile`.

![alt text](image-14.png)

```yml
# Деплой приложения: образ приезжает НЕ из GHCR напрямую,
# а через Artifactory (виртуальный docker-репозиторий).
services:
  app:
    image: localhost:8081/docker-release-local/pipeline-lab:1.0.0
    container_name: demo-app
    ports:
      - "8083:8000"
    restart: unless-stopped
```

```bash
$ curl localhost:8083/
{"message":"New release","service":"demo-app","version":"1.0.0"}
```

![alt text](image-15.png)
![alt text](image-16.png)

```bash
$ git tag v1.0.1
git push origin v1.0.1
Total 0 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/ViktorBZKL/pipeline-lab.git
 * [new tag]         v1.0.1 -> v1.0.1
 ```

```bash
$ curl localhost:8083/
{"message":"New release","service":"demo-app","version":"1.0.1"}
```

 ```bash
$ docker compose -f deploy/docker-compose.yml pull
docker compose -f deploy/docker-compose.yml up -d
curl localhost:8083/
[+] Pulling 1/1
 ✔ app Pulled                                                                                                        1.4s
[+] Running 1/0
 ✔ Container demo-app  Running                                                                                       0.0s
{"message":"New release","service":"demo-app","version":"1.0.0"}
 ```