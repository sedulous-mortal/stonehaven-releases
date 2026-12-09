# Stonehaven

Downloads and patch notes for **Stonehaven**, a fantasy game for Windows PCs.

## Get the game

1. Open the [latest release](../../releases/latest) and download **Stonehaven-Windows-SP.zip**
   ([direct link](../../releases/latest/download/Stonehaven-Windows-SP.zip)).
2. Unzip it anywhere you like, for example into `Documents\Stonehaven`.
3. Double-click **Stonehaven.exe**.

Windows may say it "protected your PC", because the game isn't signed by a big publisher yet.
Click **More info**, then **Run anyway**.

## Play with friends

When the game starts you can **Play alone**, **Join a server** or **Host a game for friends**.
To play together, one person hosts and everyone else joins. The easiest way for friends to reach
the host's PC is [Tailscale](https://tailscale.com/download), a free app that links your PCs
privately over the internet. Nobody has to change router settings.

**If you're hosting**

1. Install [Tailscale](https://tailscale.com/download) and sign in. The free Personal plan is enough.
2. Share your PC with each friend: open the [Tailscale admin page](https://login.tailscale.com/admin/machines),
   click **...** next to your PC, choose **Share**, and send them the invite link.
3. Find your Tailscale address: click the Tailscale icon in the taskbar. It starts with `100.`
   (for example `100.101.102.103`). Send it to your friends.
4. Start Stonehaven and choose **Host a game for friends**. If Windows asks whether to let
   Stonehaven use the network, click **Allow**.
5. Log in and play. Keep the game open while your friends play: the world runs on your PC.

**If you're joining**

1. Install [Tailscale](https://tailscale.com/download), sign in with a free account, and accept the
   host's invite link.
2. Start Stonehaven, choose **Join a server**, type the host's `100.` address and click **Join**.
   The game remembers it for next time.
3. Make an account on the host's server (a username and password) and create your character.
   Characters live on the host's PC, separate from your single-player ones.

The login screen may say in red that the server can't be checked. That's expected: Tailscale
already keeps the connection between your PCs private.

**Can't connect?** Check that Tailscale is switched on for both of you, that the host has
Stonehaven open on **Host a game for friends**, and that the address is the host's `100.` one.
If it still fails, the host can allow Stonehaven through Windows Firewall
(Start > "Allow an app through Windows Firewall", tick both boxes next to Stonehaven).

## Updating

Download the newest zip and unzip it over the old folder (or into a new one). Your characters
are saved separately on your PC, so they carry over.

## What's new

Every release lists what changed, newest first, on the [releases page](../../releases).
