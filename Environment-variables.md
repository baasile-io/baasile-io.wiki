# General configuration

#### `NODE_ENV`

Default value `development`. May be `heroku`, `test`.

#### `PORT`

Default value `80`.

#### `EXPRESS_SESSION_COOKIE_MAX_AGE`

Time duration in minutes of a session on the Dashboard.

#### `EXPRESS_SESSION_SECRET`

A secret string that should be randomly generated to hash the session.

# Add-ons configuration

## mLab MongoDB

#### `MONGODB_URI`

A variable that is automatically set when configuring the Heroku add-on mLab MongoDB.  
The URI of the mongodb database.

## New Relic APM

#### `NEW_RELIC_APP_NAME`

A variable that is automatically set when configuring the Heroku add-on New Relic.  
Replace with the human-readable name of the plat-form.

#### `NEW_RELIC_LOG_LEVEL`

A variable that is automatically set when configuring the Heroku add-on New Relic.  
Default value `info`, should be `trace` on development environment.

#### `NEW_RELIC_LOG`

A variable that is automatically set when configuring the Heroku add-on New Relic.  
Defaulty set with value `stdout` (standard output), may be a path to a log file.

#### `NEW_RELIC_NO_CONFIG_FILE`

Because the plat-form is packaged without the file `.newrelic.yml`, this variable must be set to `false`.  
Otherwise refer to the [New Relic documentation](https://docs.newrelic.com/docs/agents/nodejs-agent/installation-configuration/install-nodejs-agent)

## SendGrid

#### `SENDGRID_USERNAME`

A variable that is automatically set when configuring the Heroku add-on SendGrid.  
The username for the mailer plat-form.

#### `SENDGRID_PASSWORD`

A variable that is automatically set when configuring the Heroku add-on SendGrid.  
The password for the mailer plat-form.

## Slack integration

#### `SLACK_WEBHOOK_URL`

The URI where to send webhooks from the platform to Slack.  
Slack must also be configured to allow webhooks.

#### `SLACK_CHANNEL_SUFFIX`

Default channel is built with the concatenated strings `#notif_` and this environment variable.  
Default to `development`.

## AWS S3

#### `AWS_ACCESS_KEY_ID`

The client ID.

#### `AWS_SECRET_ACCESS_KEY`

The secret key.

#### `AWS_DEFAULT_REGION` 

The region to use.

#### `S3_BUCKET`

The name of the S3 bucket.