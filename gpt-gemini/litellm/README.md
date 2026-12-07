
```bash
curl -sSLO https://github.com/BerriAI/litellm/raw/main/litellm/deploy/docker/docker-compose.quickstart.yml

printf 'LITELLM_MASTER_KEY=sk-%s\nLITELLM_SALT_KEY=sk-%s\n' "$(openssl rand -hex 32)" "$(openssl rand -hex 32)" > .env

docker compose -f docker-compose.quickstart.yml up -d

docker pull docker.litellm.ai/berriai/litellm:v1.112.2
docker pull postgres:16

LITELLM_BIND=0.0.0.0: docker compose -f docker-compose.quickstart.yml up -d

```
