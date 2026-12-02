# Laney Chat — Google Tag Manager template

Shows your [Laney](https://www.laney.app) AI chat on your own website, from Google Tag Manager.

## Set up

1. In your Laney dashboard, open **Accounts → your website chat account** and copy its **Laney address** (for example `acme.preview.laney.app`).
2. In Google Tag Manager, add a tag from the **Laney Chat** template, paste the Laney address, fire it on **All Pages**, and publish the container.
3. Back in the same dashboard panel, enter your website's address and press **Connect**. Your site opens in a new tab and the chat connects itself; the panel lists the site once it is done.

The chat shows only on sites connected this way. The tag carries no key: the loader is served from your Laney address.

Full guide: https://guide.laney.app/en/docs/customer-conversations-149b2493/website-chat (한국어: https://guide.laney.app/ko/docs/customer-conversations-149b2493/website-chat)

## Events

Chat events are pushed to the `dataLayer` for your own tags:

| Event | When |
| --- | --- |
| `laney.chat_opened` / `laney.chat_closed` | The visitor opens or closes the chat |
| `laney.chat_started` | The visitor starts a conversation |
| `laney.conversion` | A booking or lead is saved (`laney_conversion`, `laney_event_id`, `laney_value`, `laney_currency`) |

Open the chat from your page with `LaneyChat('open')`, or add `data-laney-open` to any element.

## Permissions

The template injects one script, `https://<your address>.laney.app/embed.js`, and reads and writes the `LaneyChat` / `_laneyChatQ` globals that queue page commands.

## Support

Open an issue in this repository, or contact Laney support.
