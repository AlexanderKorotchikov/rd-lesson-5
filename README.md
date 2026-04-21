Зараз docker-compose.yaml для swarm деплоя, для просто білда замінити image на build: .

- docker compose up --build -d
- docker compose down

swarm
- docker compose up --build -d
- docker stack deploy -c docker-compose.yaml my-stack