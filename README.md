# Stream Team (Twitch extension)

A small tab sits at the bottom left of the video while the broadcaster is live. It slides out on its own every few minutes (default 5) and on click, showing the broadcaster's stream team. Each person links to their Twitch channel, with a LIVE badge when they are streaming.

## Broadcaster settings (config.html)
- Add team members by Twitch username.
- Pick the tab color and the tray color. Text color adjusts itself for readability. Reset puts the defaults back.
- Choose how often it slides out (1 to 60 minutes, or 0 for never).

## Notes
- Twitch does not let extensions follow someone for a viewer, so each person is a one-click link to their channel, where the viewer follows.
- Names and avatars are written to the page as plain text, and colors are checked before use.
- Outside Twitch the files run in test mode and save to the browser only.
- Extensions must pass Twitch review before anyone else can install them.
