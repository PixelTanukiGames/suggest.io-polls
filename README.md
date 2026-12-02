# Suggest.io the Suggestion Poll Overlay

Chat suggests poll options, upvotes them and spends channel points for additonal upvotes, on an overlay for OBS or Streamlabs Desktop.
<p align="left">
  <img src="Pixel%20Tanuki%20Games%20Logo.png" alt="Pixel Tanuki Games Logo" width="15%">
  &nbsp;&nbsp;&nbsp;
  <img src="Tentacle%20logo.png" alt="Tentacle Logo" width="15%">
</p>

Stable Build 1 · December 1, 2026 · Pixel Tanuki Games · Made with [Tentacle](https://www.tentacle.live)

- [OBS setup](#obs-setup)
- [Streamlabs Desktop setup](#streamlabs-desktop-setup)
- [Online panel](#online-panel-optional)
- [Mods](#mods)
- [Chat commands](#chat-commands)
- [How it works](#how-it-works)
- [Test checklist](#test-checklist)
- [Troubleshooting](#troubleshooting)
- [Good to know](#good-to-know)

> **Set up off stream.** The sign-in code can show on the overlay. Streamlabs Desktop steps are not yet confirmed, and build 8's dock and online features are not yet fully confirmed in OBS.

## OBS setup

1. **Download** Get the latest version from the [Releases page](https://github.com/pixeltanukigames/suggest.io-polls/releases/latest). Download `Suggestion-Poll-v1.1.zip` under **Assets**, not "Source code".
2. **Clear the way [As Applicable].** Remove older poll sources and docks. In Twitch, delete any hand-made **Add a poll option** or **Extra vote** rewards.
3. **Add the overlay.** Add a **Browser** source, tick **Local file**, pick `suggestion-poll-v1.1.html` and set about 520 × 750.
4. **Turn on OBS WebSocket.** Open **Tools › WebSocket Server Settings**, enable the server and note the password and port.
5. **Link the overlay.** Right-click the source, choose **Interact**, enter the password and port, then press **Link controls**. No password box? Shift+double-click the overlay's title.
6. **Add the control dock.** Open **Docks › Custom Browser Docks**. Add **Poll Controls** with the file's address, like `file:///C:/Users/you/Poll/suggestion-poll-controls-v1.html`. Enter the same password and port, then press **Connect**.
7. **Choose embedded mode.** In the Interact window, press **Use Tentacle (embedded)** if you see it.
8. **Sign in to Twitch.** Press **Connect** (or **Sign in again**), then **Copy link** and open it in your browser. Check the code matches (**Copy code** copies it), then approve.
9. Optional: Open `suggestion-poll-controls-v1.1.html` in the browser for the same controls in browser.

After sign-in, both rewards are created for you.

## Streamlabs Desktop setup

1. **Download** Get the latest version from the [Releases page](https://github.com/pixeltanukigames/suggest.io-polls/releases/latest). Download `Suggestion-Poll-v1.1.zip` under **Assets**, not "Source code".
2. **Clear the way.** Remove older poll sources, and close OBS if the poll is set up there. In Twitch, delete any hand-made **Add a poll option** or **Extra vote** rewards.
3. **Add the overlay.** Add a **Browser Source**, turn on **Local File**, pick `suggestion-poll-v1.1.html` and set about 520 × 750. Leave **Shutdown source when not visible** and **Refresh browser when scene becomes active** off.
4. **Open Interact.** Right-click the source and choose **Interact**. Ignore the OBS password box.
5. **Choose embedded mode.** Press **Use Tentacle (embedded)** if you see it.
6. **Sign in to Twitch.** Press **Connect** (or **Sign in again**), then **Copy link** and open it in your browser. Check the code matches (**Copy code** copies it), then approve.
7. **Add the control panel.** In the same scene, add a second Browser Source named **Poll Controls** with the Streamlabs controls file, 420 × 900, both options off.
8. **Keep it off stream.** Drag **Poll Controls** completely outside the preview canvas and check none of it shows. Right-click it and choose **Interact** to use it.

After sign-in, both rewards are created for you.

## Online panel (optional)

Control the poll from any web browser. It starts switched off.

1. **Turn it on.** In your OBS dock or Streamlabs control panel, go to **Online control** and press **Turn on**. Or Interact with the overlay, Shift+double-click its title and press **Turn on online control**.
2. **Copy your code.** Press **Copy my code**. The code is copied, never shown.
3. **Open the panel.** Open your online panel link, or open `suggestion-poll-online-v1.1.html` in a browser. Paste the code and press **Connect**. The overlay must be running.

**Online panel link:** _https://pixeltanukigames.github.io/suggest.io-polls/index.html_

### Dock it in Streamlabs

This needs a web address. A file on your computer won't load here.

1. Go to **Editor › Layout Editor**.
2. Drag **Website** into the layout, paste your online panel link and press **Save Changes**.
3. Paste your code into the docked panel and press **Connect**.

## Mods

| | |
|---|---|
| **Add a mod** | Tick **Let mods use the online panel**, press **Copy mod code**, and send it privately with the link. |
| **Mods can** | Open, close, end, reset, hide or show the poll, remove or refund options, set entries and timer, manage bans and post the chat message. |
| **Mods can't** | Sign in to Twitch or change announcements, voting, character limit, colors, costs, default settings or codes. |
| **Cut off access** | Press **New mod code** twice, or untick the box. For your own code, use **New code** in your local panel. |

## Chat commands

`!poll` commands are for the streamer and moderators.

| Level Required |Command | What it does | 
|---|---|---|
| Anyone   | `!vote 2` | Anyone: free vote for option 2 |
| Anyone   |`!pollhelp` | Anyone: post the current poll message |
| Moderator|`!poll open` / `!poll close` | Open or close the poll |
| Moderator| `!poll end` | Show the winner with confetti (no confirmation) |
| Moderator|`!poll reset` | Clear the poll (no confirmation) |
| Moderator|`!poll hide` / `!poll show` | Hide or show the overlay |
| Moderator|`!poll help` | Post the chat message now |
| Moderator|`!poll remove 2` | Remove option 2, points are kept |
| Moderator|`!poll refund 2` | Remove option 2 and refund it |
| Moderator|`!poll timer 5` / `!poll timer off` | Close after 5 minutes, or turn the timer off |
| Moderator|`!poll entries 10` / `!poll entries off` | Limit entries to 10, or remove the limit |
| Moderator|`!poll more` | On a full poll, allow more entries |
| Moderator|`!poll ban name` / `!poll unban name` | Ban or unban a viewer |
| Moderator|`!poll banword word` / `!poll unbanword word` | Ban or allow a word or phrase |

## How it works

- **Points:** Suggestions cost 500 and extra votes 100 until you change them. They stay pending in Twitch until you End or Reset, so they can be refunded.
- **Voting:** Each viewer gets one free vote and can move it, unless you untick that setting. Extra votes have no per-viewer limit.
- **Entries and timer:** A full or timed-out poll closes. To reopen a full one, change the entry mode or allow more entries.
- **Bans:** A banned viewer's options and votes are removed, with no refund. Options with a banned word are removed and refunded.

## Test checklist

Use a second account or a friend who isn't a mod.

### Suggestions and votes

- [ ] Redeem **Add a poll option** twice. Options #1 and #2 appear.
- [ ] Type `!vote 1`, then `!vote 2`. The free vote moves.
- [ ] Redeem **Extra vote** with `2`, then `99`. The first counts and the second refunds.
- [ ] Use **Remove + refund** on an option. The points come back.

### Poll settings

- [ ] Limit entries to 2 and fill it. The poll closes. Allow more entries and it reopens.
- [ ] Set a 1 minute timer. The poll closes on its own.
- [ ] Check the open, closed and result messages appear in chat.
- [ ] Ban a word, then try suggesting it. The points are refunded.
- [ ] Press **End poll** twice. The winner and confetti show.

### Dock or control panel

- [ ] Change colors and costs, then press **Default settings** twice.
- [ ] A non-mod types `!poll reset`. Nothing happens.
- [ ] Refresh the overlay source. The poll and sign-in are still there.

### Online and mods

- [ ] Connect the online panel and close, then open the poll.
- [ ] A mod connects with the mod code and sees fewer settings.
- [ ] Make a new mod code. The old one stops working.

## Troubleshooting

| Problem | What to try |
|---|---|
| OBS: blank dock or file error | Check the address starts with `file:///`, uses forward slashes and ends in the file name. |
| OBS: waiting, or not responding | Check the source uses the v1 file. The overlay's link line should show **connected** and **build 1**. |
| Streamlabs: panel not responding | Check both Browser Sources are in the active scene, then refresh them. |
| Streamlabs: Website box is empty | Check the link starts with `https://` and opens in a normal browser. |
| Overlay not found | Check the overlay is running, online control is on and the code is current. |
| Code not accepted | Copy the code again. Check it wasn't replaced with a new one. |
| Copy failed | Report it, with the app you used. |

## Good to know

- Codes work like passwords. Never show them on stream or put them in chat or GitHub.
- Online control uses the free PeerJS service. It can go down, and some networks may block remote connections.
- Press **End poll** before ending stream. This pauses the rewards and settles pending redemptions.
- The overlay shows the top 8 options. It uses Tentacle 1.3.0-alpha.2, an alpha version.
- Channel point rewards require Twitch Affiliate or Partner.
- **Reporting a problem:** send the step, what you saw and a screenshot with no codes in it.

---

© 2026 Pixel Tanuki Games · Made with [Tentacle](https://www.tentacle.live)
<p align="left">
  <img src="Pixel%20Tanuki%20Games%20Logo.png" alt="Pixel Tanuki Games Logo" width="15%">
  &nbsp;&nbsp;&nbsp;
  <img src="Tentacle%20logo.png" alt="Tentacle Logo" width="15%">
</p>
