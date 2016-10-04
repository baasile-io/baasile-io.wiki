## Express session

#### `EXPRESS_SESSION_COOKIE_MAX_AGE`

Time duration of a session on the Dashboard.

#### `EXPRESS_SESSION_SECRET`

A secret that should randomly generated to hash the session.

# mLab MongoDB

#### `MONGODB_URI`

#### `NODE_ENV`

#### `PORT`

# New Relic APM

#### `NEW_RELIC_APP_NAME`

A variable that is automatically set when configuring the Heroku add-on SendGrid.

#### `NEW_RELIC_LOG`

#### `NEW_RELIC_LOG_LEVEL`

#### `NEW_RELIC_NO_CONFIG_FILE`

Because the plat-form is packaged without the file `.newrelic.yml`, this variable must be set to `false`.  
Otherwise refer to the [New Relic documentation](https://docs.newrelic.com/docs/agents/nodejs-agent/installation-configuration/install-nodejs-agent)

# SendGrid

#### `SENDGRID_USERNAME`

A variable that is automatically set when configuring the Heroku add-on SendGrid.

#### `SENDGRID_PASSWORD`

A variable that is automatically set when configuring the Heroku add-on SendGrid.

# Slack integration

#### `SLACK_WEBHOOK_URL`

The URI to allow webhooks from the plate-form to Slack.  
Slack must also be configured to allow webhooks.