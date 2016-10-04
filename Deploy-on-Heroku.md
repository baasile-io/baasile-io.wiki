## Configure

Be sure to declare the following variables:
- `NODE_ENV=heroku`
- `NEW_RELIC_NO_CONFIG_FILE=false`

## Configuration file `Procfile`

Create a file `Procfile` at root level:

```
web: node bin/www.js
```