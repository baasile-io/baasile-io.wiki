# Config

[TODO]

# Adding new static files

1. Add the static files into the "public" directory.
2. Then add the paths to these files into the app config "config/app.js" in the following array: `dashboard.assets.sources`
3. Use the helper function `getAssetUri()` inside the HTML views (eg. `<%= getAssetUri('assets/images/api-cpa.ico') %>`)
4. Deploy on remote server and the run the task `node bin/www.js s3.task` (for Heroku: `heroku run --app APP_NAME "node bin/www.js s3.task"`)