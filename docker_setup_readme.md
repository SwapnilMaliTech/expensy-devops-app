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

## Docker Production Build With API URL Variables

```bash
docker build --build-arg NEXT_PUBLIC_API_URL=https://api.yourdomain.com -t expensy_frontend ./expensy_frontend
docker images expensy_frontend
```
