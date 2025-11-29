# Customization

This document helps you find your way through customizing your Mediaserver. Current ways of customization are

- [Document Stores](#document-store-config)
- [Translations](#translations)
- [Plugins](#plugins)

## Document Store Config

You can customize your Mediaserver to use multiple locations to store its data (Thumbnails and files). This is done via the Document Store Configuration file. It has the following content:

```json
{
  "stores": [
    {
      "path": "<path>"
    },
    // ...
  ]
}
```

Every entry in the `stores` field is one location that the Mediaserver writes files to. It is recommended (but not necessary) to create a partition for your Mediaserver to limit the amount of data that can be written by the Mediaserver. You need to make sure that your partition is mounted on boot. 

## Translations

You can install additional translations for your frontend. For that, you need to change the content of the frontend [manifest.json](#frontend-manifest). 

To install a translation, you need to download that languages translation file. It is usually called something like `CC.json` (CC is the country code, i.e. `fr.json` for french). 

In the frontend manifest file we add the translation: 

```json
{
  "plugins": [],
  "translations": [
    {
      "lang": "fr",
      "path": "/translations/fr.json",
      "name": "French",
      "localName": "Français",
      "flag": "🇫🇷"
    }
  ]
}
```

Now we need to add the translation to the frontend container (edit the `docker-compose.yml`):

```yml
services:
  # ...
  frontend:
    # ...
    volumes:
      # ...
      - ./fr.json:/var/www/html/translations/fr.json
```

When you restart your frontend now, you should be able to see the new language in the settings. 

## Plugins

Plugins can be installed for the frontend and the backend. They change the way your Mediaserver processes different files. By default your Mediaserver comes with plugins for PDF files, Audio files, Video files and Image files. If you are commonly working with CSV files, it makes sense for you to install a CSV plugin. For that you need to change the backend [manifest.backend.json](#backend-manifest) and frontend [manifest.frontend.json](#frontend-manifest). 

To install a plugin you need its frontend and backend implementation (usually called `TYPE.backend.js` and `TYPE.frontend.js`, where TYPE is the name of the plugin). 

You need to add the plugin to both manifest files respectively:

(Frontend)
```json
{
  "plugins": [
    {
      "name": "csv-plugin",
      "url": "/plugins/csv.frontend.js",
    }
  ],
  "translations": []
}
```

(Backend)
```json
{
  "plugins": [
    {
      "name": "csv-plugin",
      "path": "./csv.backend.cjs",
    }
  ]
}
```

Finally, we need to add the plugins to the containers:

(Frontend)
```yml
services:
  # ...
  frontend:
    # ...
    volumes:
      # ...
      - ./csvPlugin.js:/var/www/html/plugins/csv.frontend.js
```

(Backend)
```yml
services:
  # ...
  server:
    # ...
    volumes:
      # ...
      - ./csv.backend.js:/usr/src/app/dist/plugins/csv.backend.cjs
```
### Important
The `.cjs` extension in the docker container volume is important!

## Manifest

### Frontend Manifest

Changing the content of the frontend manifest file depends on your way of installation. If you installed the Mediaserver from source, you can simply edit the `frontend/dist/manifest.json` file (be careful! This file may be overwritten when building a new version of the Mediaserver!). 

If you are running the mediaserver with docker, you need to create a bare `manifest.frontend.json` file in the same directory as your docker-compose.yml:

```json
{
  "plugins": [],
  "translations": []
}
```

Now you need to change the `docker-compose.yml` to overwrite the default `manifest.json`:

```yml
services:
  # ...
  frontend:
    # ...
    volumes:
      # ...
      - ./manifest.frontend.json:/var/www/html/manifest.json
```

Now restarting the frontend loads your custom manifest. 

### Backend Manifest

The manifest file for the backend works very similar to the frontend manifest file. 

Changing the content of the backend manifest file depends on your way of installation. If you installed the Mediaserver from source, you can simply edit the `server/dist/manifest.json` file (be careful! This file may be overwritten when building a new version of the Mediaserver!). 

If you are running the mediaserver with docker, you need to create a bare `manifest.backend.json` file in the same directory as your docker-compose.yml:

```json
{
  "plugins": []
}
```

Now you need to change the `docker-compose.yml` to overwrite the default `manifest.json`:

```yml
services:
  # ...
  frontend:
    # ...
    volumes:
      # ...
      - ./manifest.backend.json:/usr/src/app/manifest.json
```

Now restarting the backend loads your custom manifest.
