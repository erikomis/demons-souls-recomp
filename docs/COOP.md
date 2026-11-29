# Co-op (experimental)

> **Experimental.** Co-op is not in a release yet. An earlier developer version ran on a home network (LAN) between
> a Linux PC (the Windows build through Proton) and a Mac; this Host / Join version has so far been tested as two
> copies of the game on one PC.
> Expect problems; the [known limits](#known-limits) below are the ones found so far, not all of them.

Two players play through the same world together, in the style of the "seamless co-op" mods for the later Souls
games: no soul signs, the other player stays with you after a boss, and follows you when you travel to another area.
FROM's servers are long gone and nothing here talks to them: the host's own game is the server.

It works with the launcher's Windows, Linux (Proton) and Mac builds. The native Linux build has it too (the
Co-op row in its launcher, or `linux/native/play.sh`), but it has not been tested yet.

## Host

1. In the launcher, set **Co-op** to **Host** and press Play.
2. The launcher shows this PC's address. Tell it to the other player.
3. Load your character and play. The other player appears beside you once both of you are in the same area.

The first time you host, Windows and macOS may ask whether the game may accept incoming connections. Allow it, or
the other player cannot get in. On Linux, a distribution with a firewall turned on (Fedora and Bazzite use
firewalld, for example) needs the ports below opened in it.

## Join

1. In the launcher, set **Co-op** to **Join** and type the host's address in the box: an IPv4 address (the
   `192.168.x.x` one on the same network, or the host's Tailscale `100.x.x.x` one) or a host name. IPv6 addresses do
   not work. Add `:port` only if the host's router forwards a different outside port to the host's 36100 (forward it
   for both TCP and UDP); normally there is nothing to add.
2. Press Play and load your character. You can start before the host does: your game keeps trying to connect until
   the host's game is up. You are brought to the host by yourself, beside them, once you are both in
   the game; if the host is in another area, your game takes you there first.

The joining player needs nothing opened on their network.

The other player sees your online name over your character. On Mac and Linux it is the launcher's **Name**
setting. The Windows launcher has no Name setting: Windows uses your Windows user name, unless you put
`DES_NAME=<name>` (one word: Extra settings are separated by spaces) in the launcher's Extra settings.

A name is 3-16 letters, digits, `-` and `_`, starting with a letter (other characters are left out). If yours is
not, your OS user name is used, and if that is not either, `PS3Player`. Two players with the same name would be one
player to the game, so the joining player gets `-2` added (the name cut to 14 characters first) when the name is
the same as the host's, and also when they start before the host's game is up (the host's name is not known yet).

## Linux (Proton build / AppImage, no launcher)

The Proton build has no launcher: set co-op on the command line.

- Host: `DES_COOP=host sh linux/play.sh`
- Join: `DES_COOP=join DES_COOP_JOIN=<the host's address> sh linux/play.sh`

`DES_NAME=<name>` sets your name (default: your user name). `ip -4 addr` shows your addresses: the host gives the
`192.168.x.x` (or Tailscale `100.x.x.x`) one to the other player.

## Saves

Co-op has saves of its own, in `coop/gamedata`. The first time you play co-op they are a copy of your normal saves,
so you start with the characters you already have. From then on they are separate: what you do in co-op stays in
co-op, and your normal saves are never touched. Delete `coop/gamedata` to start over from a fresh copy.

Co-op always plays the normal game files (from `game`), whatever the launcher's Game setting says: not the PC
Remaster mod and not My models. Boss rush and co-op do not mix: with the launcher's game set to Boss rush, the Co-op
setting is ignored.

## Network

- **Same home network (LAN):** works as it is. The host's address is its local one (`192.168.x.x` and similar).
- **Over the internet**, one of these:
  - **Port forwarding** on the host's router: forward **TCP and UDP port 36100** and **UDP port 3658** to the
    host's PC. The joining player then uses the host's public address (what "what is my IP" sites show).
  - **A VPN such as [Tailscale](https://tailscale.com)** (or ZeroTier): both players install it and sign in to the
    same network; the joining player uses the host's Tailscale address (`100.x.x.x`). Nothing has to be changed on
    either router. This is the easier way.

If the joining player never appears, the usual cause is that these ports do not reach the host: a firewall prompt
that was declined, a firewall on the host, or a port forward that is missing or points at the wrong PC.

## Known limits

- **Two players only**, one host and one who joins, each with their own copy of the game on their own computer.
- **Tested:** Host / Join as two copies on one Linux PC (Proton); the developer version between a Linux PC and a Mac
  on a LAN. Not tested: Host / Join between two computers, real Windows PCs, the native Linux build, play over the
  internet, most areas and bosses.
- **When the joining player goes down** they do not die: "YOU DIED" shows, and a few seconds later they get up next
  to the host with full health, losing nothing.
- **When the host dies**, the game's own death runs for the host (back to the archstone, souls dropped as usual),
  and the other player is brought back to them after a few seconds.
- **Boss kills count for both.** A boss killed together is also marked dead in the joining player's own world when
  they go home (when the host stops hosting).
- **"<name> has left." boxes** can pop up on either screen while the session reconnects (after a death, or when the
  host changes area); the game presses OK on them by itself. Any other message box open at that moment gets the
  same press.
- Before both players are in the game, the joining player may connect and drop a few times. That is expected; it
  settles once both are in the same area.
- Walking into another part of the same world, fog gates and the Nexus are not tested yet.

Developers: [COOP_DEV.md](COOP_DEV.md) has how it works and how it was tested.
