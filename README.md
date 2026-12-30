# AMP Discord Webhook

[Engineering portfolio](https://github.com/MatthewSak/engineering-portfolio)

A Node.js utility that checks an AMP application instance and posts the reported state to a Discord webhook. It distinguishes **Running**, **Stopped**, **Stopping**, **Starting**, **Updating**, and **Sleeping**.

![Example of an AMP application status update in Discord](https://user-images.githubusercontent.com/88901901/147172828-0f51c665-7e5c-47b2-9dd9-bb664943f8b6.png)

## Setup

Clone this repository and edit the settings at the top of [`DiscordWebhook.js`](DiscordWebhook.js).

```javascript
var instanceid = "INSTANCE_ID"
var server = "ARK"
var corsproxy = "https://cors.proxy.com/?"
var panelurl = "https://my.panel.url/"
var apiusername = "USERNAME"
var apipassword = "PASSWORD"
var webhook = "https://discord.com/api/webhooks/12345/12345"
```

In the AMP panel, open the instance in a new tab and copy the ID from the URL. Set the display name in `server` and provide your own panel URL, API account credentials, and Discord webhook URL. If your setup requires a CORS proxy, use one you control. Keep real credentials and the webhook URL in your local copy.

## Run

```sh
cd AMP-Discord-Webhook
npm install
node DiscordWebhook.js
```

The script signs in to the configured AMP panel, reads the selected instance, and sends the update to Discord. Dependencies are listed in [`package.json`](package.json).

## Data flow

```mermaid
flowchart LR
    Runner["Node.js status check"] -->|"Read instance state"| Panel["AMP panel"]
    Panel --> State["Reported application state"]
    State --> Message["Format a Discord update"]
    Message --> Webhook["Configured Discord webhook"]
```

The status check reads the application state from AMP and formats it for the Discord destination.

## Engineering report and project files

[Engineering report (PDF)](docs/engineering-report.pdf) · [Report source (Markdown)](docs/engineering-report.md)
