## Installation

Deploying the PhishCatch server is as simple as cloning this repo, building an image using the Dockerfile, and deploying. For info on building and running Docker images, follow the [Docker Getting Started documentation](https://docs.docker.com/get-started/).

_Note: This server is intended to be used for rapid deployment and is generally barebones. We recommend tailoring the functionality to meet the needs of your organization. In this instance, we're using this as a relay for Slack alerts. Logs are ingested from the container host and forwarded to our SIEM._

### Environmental variables

The PhishCatch server needs to be configured with two environmental variables to be fully functional. For info on declaring environment variables, see the [Docker environment variables documentation](https://docs.docker.com/compose/environment-variables/).

- **PRESHARED_KEY**: An arbitrary string that will also be set in the configuration of the browser extension to enable external alerting. 
- **SLACK_WEBHOOK**: The URL of the Slack webhook that will be used for triggering alerts. For info on setting up an incoming webhook, see the [Slack documentation](https://api.slack.com/messaging/webhooks).

