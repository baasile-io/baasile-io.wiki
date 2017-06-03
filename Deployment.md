# Deploy on Heroku (Node.JS)

## Configuration file

Create a file `Procfile` at root level:

```
web: node bin/www.js
```

## Environment variables

Be sure to declare the following variables at least:
- `NODE_ENV=heroku`
- `NEW_RELIC_NO_CONFIG_FILE=false`
- `TZ=Europe/Paris`