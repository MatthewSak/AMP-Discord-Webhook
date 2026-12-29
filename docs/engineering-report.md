# AMP Status Updates over Discord

**Matthew Sakhno · Engineering report**

## Objective

Show the reported state of one AMP application instance in a Discord channel so someone monitoring the application can check its status without opening the panel. This is a small Node.js integration built around the panel’s response.

## Control flow

| Step | Responsibility | Failure to check |
|---|---|---|
| Authenticate to the configured AMP panel | Obtain the session needed for an instance query. | Invalid credentials or an unavailable panel. |
| Read the selected instance | Use the configured instance ID and interpret the returned application state. | An incorrect ID, missing instance, or unrecognized state. |
| Send a status message | Publish to the selected Discord channel through its webhook. | Invalid webhook, transient network errors, or rate limits. |

The source distinguishes Running, Stopped, Stopping, Starting, Updating, and Sleeping. The public README shows an example of a status post. Application state comes from the panel, so delivery to Discord does not provide an independent application health check.

## Run and validate

1. Install the dependencies listed in [package.json](../package.json). Follow the repository setup for [DiscordWebhook.js](../DiscordWebhook.js).
2. In an authorized test setup, use a test instance and a dedicated Discord channel. Keep the panel credentials and webhook URL in local configuration.
3. Start the script. Compare the posted status against the panel for at least one steady state and one transition.
4. Check an invalid test instance or temporarily unavailable endpoint. Record the observed behavior before relying on this script for unattended monitoring.

The existing JavaScript passed `node --check` during this documentation pass. There was no live login or message delivery test. The next engineering checks would be error handling, retries, and duplicate status posts during repeated polling.

[Project README and example message](../README.md)
