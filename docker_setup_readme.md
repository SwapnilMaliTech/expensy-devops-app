# Docker build containers

## Docker Desktop - Local Build Container

***Single Bash script file (`start.sh` - Linux/macOS)***

**Make it executable and run it:**

```bash
chmod +x start.sh
./start.sh
```

**Verification:** Confirm the final `docker ps` output shows `mongo`, `redis`, `backend`, and `frontend` all with status `Up`, then open `http://localhost:3002`.

---

### Docker Production Build (expensy_backend) With ENV Variables

***Add Variable with value in jenkins OR github actions variables***

```txt
PORT=8706
MONGO_INITDB_ROOT_USERNAME=root
MONGO_INITDB_ROOT_PASSWORD=example
DATABASE_URI=mongodb://root:example@mongo:27017?authSource=admin
REDIS_HOST=redis
REDIS_PORT=6379
REDIS_PASSWORD=randomredispassword
```

```bash
docker build -t expensy_backend ./expensy_backend
docker images expensy_backend
```

### Docker Production Build (expensy_frontend) With API URL ENV Variable

***Add Variable with value in jenkins OR github actions variables***

```txt
NEXT_PUBLIC_API_URL="https://api.yourdomain.com"
```

```bash
# assuming that you configured env variable 
# (use this command inside groovy or git pipeline)
docker build --build-arg NEXT_PUBLIC_API_URL=${NEXT_PUBLIC_API_URL} -t expensy_frontend ./expensy_frontend
docker images expensy_frontend

# directly using env in docker commands
# (can be used locally)
docker build --build-arg NEXT_PUBLIC_API_URL=https://api.yourdomain.com -t expensy_frontend ./expensy_frontend
docker images expensy_frontend
```
