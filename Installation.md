# Preparation

You may want to create a separate partition for your Mediaserver. See [here](./Customization#document-store-config) for details. 

# Installation

The following methods of installation are provided:

- [Docker (recommended)](#docker)
- [From Source](#from-source)

## Docker

You need [Docker](https://docs.docker.com/engine/install/) to be installed for this method to work. 

You can use [this](./Minimal-Docker-Compose.md) minimal docker compose setup to start the database, the redis, the backend and the frontend of your Mediaserver. You will need to create two additional files: the document store config (read more about that file [here](./Customization.md#document-store-config)) and the `.env` file:

```sh
POSTGRES_DB=mediaserver
POSTGRES_USER=<your-user>
POSTGRES_PASSWORD=<your-password>
```

Instead of storing your secrets in plain in the environment file, you can also use docker secrets for improved security. Create a new secret with
```sh
printf "create-a-strong-password" | docker secret create postgres_password -
```

Now edit the docker-compose.yml to use that secret:
```yml
services:
  server:
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/postgres_password
    secrets:
      - postgres_password

  postgres:
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/postgres_password
    secrets:
      - postgres_password
```

Every environment variable used by the Mediaserver can also be read from a file by appending `_FILE` to the environment variable name. When both `MY_PARAMETER` and `MY_PARAMETER_FILE` are provided, the Mediaserver will use the value from `MY_PARAMETER`. 

### Important:
For your document store paths to work correctly, you need to specify them in the `services.server.volumes` list:

```yml
services:
  server: 
    volumes:
      - - /mnt/my-created-partition:/store-0
```

## From Source

You can also build this software from source. You need to install the following dependencies:

- [git](https://git-scm.com/install/)
- [PostgreSQL 16+](https://www.postgresql.org/download/)
- [Redis](https://redis.io/docs/latest/operate/oss_and_stack/install/archive/install-redis/)
- [NodeJs](https://nodejs.org/en/download) (Version 20+)
- `npm` (ussually shipped with NodeJs)
- [Nginx](https://nginx.org/en/docs/install.html) or [Nginx for Windows](https://nginx.org/en/docs/windows.html)
- [imagemagick](https://imagemagick.org/script/download.php)
- [ghostscript](https://ghostscript.com/releases/gsdnld.html)

Install PostgreSQL and Redis and follow the instructions to get them running (remember the user and password you created!). 

Clone the Mediaserver repository and checkout the version you want to use:
```sh
git clone git@github.com:de-treelab/mediaserver.git
git checkout v1.0.3
```
Now run `npm run build` in the `./server` and `./frontend` directories respectively to create the `./server/dist` and `./frontend/dist` directories. 

Install `env-cmd` to easily start node with a pre-configured environment:
```sh
npm install -g env-cmd
```

Write the following environment to a file called `.env`:
```sh
BACKEND_URL=your-backend-url
BACKEND_PORT=8080
WEBSOCKET_PORT=8081

POSTGRES_PORT=<your-postgres-port>
POSTGRES_DB=<your-database-name>
POSTGRES_USER=<your-user>
POSTGRES_PASSWORD=<your-password>

REDIS_PORT=<your-postgres-port>

DOCUMENT_STORE_CONFIG_PATH=<path-to-your-document-config>
```
See [your-backend-url](#your-backend-url) for details on the backend URL. 

For postgres, the default port is 5432 and for redis the default port is 6379. 

You need to create a document store configuration. Follow the steps [here](./Customization#document-store-config) to proceed. 

You can now start the backend with
```sh
npx env-cmd -f .env node ./dist/index.js
```

Alternatively, use a tool like [qckwinsvc](https://stackoverflow.com/a/35572468) on Windows or [systemd](https://stackoverflow.com/a/29042953) on Linux to create a service that automatically runs and restarts your Mediaserver for you. 

For the frontend, write the following content to `/etc/nginx/conf.d` (C:\nginx\conf\nginx.conf on Windows) and replace `PATH_TO_DIST` with your filepath to the created dist folder:
```nginx
worker_processes auto;

events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    server {
        listen 80;
        server_name localhost;

        location / {
            root PATH_TO_DIST; 
            index index.html index.htm;
            try_files $uri /index.html =404;
        }
    }
}
```

Run the following script in a terminal (git bash on Windows!) in the `./frontend` directory (again replacing PATH_TO_DIST):
```sh
MEDIASERVER_BACKEND_URL: "http://your-backend-url:8080"
MEDIASERVER_WEBSOCKET_URL: "ws://your-backend-url:8081"

# Prepare the frontend to run correctly
./env.sh --asset-dir PATH_TO_DIST
```
See [your-backend-url](#your-backend-url) for details on the backend URL. 

Start the frontend using Nginx:
```
nginx -g 'daemon off;'
```

You probably also want to run nginx as a service. See [here](https://stackoverflow.com/a/41467168) for a windows solution or run the following commands on Linux systems (with systemd):

```sh
sudo systemctl enable nginx
sudo systemctl start nginx
```

You should now be able to access the frontend via [http://localhost](http://localhost). 

### Your Backend URL

If you are running this Mediaserver locally on your home network, the backend URL is probably just the local (!) ip address of the computer running the backend. You can see your local ip address by running `ifconfig` (or `ipconfig` on Windows). You need to make sure that your local server IP does not change. This is easily done in your Router configuration (usually in the network overview or in the DHCP settings of your router). 
