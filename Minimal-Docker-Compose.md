```yml
services:
  server:
    image: treelabmediaserver/mediaserver-backend:stable
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: always
    environment:
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      REDIS_HOST: redis
      REDIS_PORT: 6379
      DOCUMENT_STORE_CONFIG_PATH: /config.json
      BACKEND_PORT: 8080
      WEBSOCKET_PORT: 8081
    volumes:
      - /tmp:/tmp
      - ./documentStoreConfig.json:/config.json
    ports:
      - 8080:8080
      - 8081:8081
    healthcheck: 
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 5s
      retries: 3

  postgres:
    image: postgres:16
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "dev"]
      interval: 5s
      timeout: 5s
      retries: 5
    restart: always
    volumes:
      - postgres_data:/var/lib/postgresql/data
    
  redis:
    image: redis:latest
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 5
    restart: always
    volumes:
      - redis_data:/data

  frontend:
    image: treelabmediaserver/mediaserver-web:stable
    depends_on:
      server:
        condition: service_healthy
    restart: always
    environment:
      MEDIASERVER_BACKEND_URL: "http://${BACKEND_URL}:8080"
      MEDIASERVER_WEBSOCKET_URL: "ws://${BACKEND_URL}:8081"
    ports:
      - 80:80

volumes:
  postgres_data:
  redis_data:
```