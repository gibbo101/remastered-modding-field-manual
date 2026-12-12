---
title: Online play for a mod
description: The base game turns its online play off for a mod, but a mod can bring its own. The launcher's LAN game is plain UDP; hook its sendto and connect, give each remote player a loopback address, and carry the traffic over Steam's networking, with Steam lobbies for the game list. Relay-only keeps every player's IP address hidden, as in the base game's own online play.
tags: [engine, multiplayer, online, lan, steam, launcher, advanced]
holds_for: Steam build 21590013
status: verified
unproven: [two players on one local network with relay-only, a Steam invite into a mod's game, more than three human players in one match]
---

> [!NOTE]
> EA has not endorsed and does not support this product.

# Online play for a mod

## When you need this

When players of your mod want to play friends who aren't on their network. With a mod enabled the base game's
online play is off ([LAN games](lan-games.md)), so without this a mod's multiplayer stops at the router. A mod
whose players only meet on one network can skip it.

It needs the Steam version of the game: the EA app and Epic copies have no Steam client to carry the traffic.

> [!WARNING]
> **Fragile in one place.** The networking below hooks two of the launcher's imports (`ClientG.exe`'s WS2_32
> `sendto` and `connect`), which needs no code addresses; check both imports are there before hooking. Landing the
> player in the lobby from a screen of your own calls the launcher's internal handlers: see
> [New screens and buttons](../front-end/new-screens-and-buttons.md) for how to call them safely, and turn the
> feature off on a launcher whose code doesn't match.

## How a LAN game talks

The launcher's LAN game is plain UDP, and each player's launcher takes part in it:

- **The lobby** is broadcasts from port 24298 to `255.255.255.255:24298`, from every player. A message carries no
  address: a receiver takes the sender's from the packet. The launcher logs each in `log/LogFile_0.txt` as
  `BCMsgID::Dispatch -- Msg: <name>, From: <address>:24298`.

  | Message | Sent by | When |
  |---|---|---|
  | `BC_FIND_SERVERS_MESSAGE` | a player on the Join tab | every 5 s |
  | `BC_ANNOUNCE_SERVER_MESSAGE` | the host | in reply to a search |
  | `BC_UPDATE_MATCH_DATA_MESSAGE_ID` | the host | every 3 s: name, map, version, rules and the enabled mods as JSON |
  | `BC_REQUEST_JOIN_SERVER_MESSAGE`, `BC_JOIN_MATCH_RESPONSE_MESSAGE` | joiner, host | on Join |
  | `BC_SET_FACTION_MESSAGE`, `BC_SET_READY_MESSAGE`, `BC_CUSTOM_MAP_VERIFY_MESSAGE_ID`, ... | everyone | in the lobby |

- **The match.** At Start each joiner's launcher connects to the host's instance server on UDP 16000 (up to 16031),
  encrypted and keyed to the player's Steam ID, at the address the host's launch message came from. The host's own
  launcher connects over `127.0.0.1`.

Broadcasts stop at the router, so a friend elsewhere never sees the lobby. Everything below carries these two
streams somewhere else, and leaves the launcher's own protocol, join check (MODS REQUIRED) and match untouched.

## Carrying it over Steam

The launcher already links Steam's lobby and networking interfaces, and `steam_api.dll` in the game folder exports
their flat API, so the copy of your DLL that the launcher loads at start-up can use them from a thread of its own:
`SteamAPI_SteamMatchmaking_v009`, `SteamUser_v023`, `SteamUtils_v010`, `SteamNetworkingMessages_SteamAPI_v002` and
`SteamNetworkingUtils_SteamAPI_v004`, with the player logged in.

1. **A Steam lobby per game.** The host creates a public lobby and tags it with `SetLobbyData` (your own protocol
   key, the host's name, the mod's version and add-ons, the map). Others list lobbies with a string filter on that
   key and the worldwide distance filter. Lobbies are listed per Steam app, so a mod's sit beside the base game's,
   but the base game's browser filters on its own keys and never shows them.
2. **A loopback address per remote player.** Give each other member of the lobby an address of its own,
   `127.0.0.2` upward, and bind a socket there on 24298. A lobby message that arrives over Steam from that member is
   sent from their socket to the launcher at `127.0.0.1:24298`, so the launcher sees an ordinary LAN player at
   `127.0.0.2`.
3. **Hook `sendto`** (WS2_32 ordinal 20 in the launcher's imports). The lobby broadcast goes to every member over
   Steam instead of the LAN; a datagram sent to a member's loopback address goes to that member over Steam.
4. **Hook `connect`** (ordinal 4) for the match. Before the joiner's first datagram reaches `127.0.0.N:16000`, bind
   a stand-in socket there; what it hears travels over Steam to the host, where a socket at the joiner's loopback
   address hands it to the local instance server, and the replies come back the same way. On the host, forward only
   to the instance servers' ports.
5. **Use two Steam channels of your own** (`SendMessageToUser`), one for lobby messages and one for the match; the
   launcher leaves other channels alone. Sends can be unreliable and unbuffered: the launcher's protocol already
   copes with loss.

Each side should send before it expects to receive: that opens the session without handling Steam's
session-request callback. Steam's API calls can be polled from your thread (`IsAPICallCompleted`,
`GetAPICallResult`) even though the launcher runs Steam's callbacks itself.

## Relay-only: no player sees another's IP address

By default Steam connects two players directly when it can, which hands each the other's public IP address. Set
`k_ESteamNetworkingConfig_P2P_Transport_ICE_Enable` (104) to `k_nSteamNetworkingConfig_P2P_Transport_ICE_Enable_Disable`
(0) with `SteamAPI_ISteamNetworkingUtils_SetGlobalConfigValueInt32` before any session, and every session runs
through Valve's relays instead. If Steam refuses the setting, keep online play off.

That matches the base game: in a captured vanilla online match every packet went to EA's server, never to another
player. Across two networks the relay cost no noticeable lag; in one session the direct and relayed pings to the same
player were within a millisecond.

## Traps

- **Message layout.** In the game's SDK the sender's identity in `SteamNetworkingMessage_t` starts at byte 12,
  not 16.
- **Lobby owners move.** When the host leaves, Steam hands the lobby to another member instead of closing it, so a
  joiner should watch for the owner changing and leave.
- **Lobby data is public to the app.** Anyone listing the game's lobbies can read every key, so a "private" game's
  code in its lobby data keeps it off your list, not out of sight.
- **Two paths to one player.** If two players on one network also hear each other over Steam, they get every
  message twice; the later copy of the launch message sets the address a joiner connects to, and a second connection
  for the same Steam ID is rejected. While in an online lobby, send the lobby broadcast only over Steam.
- **Loop the lobby broadcasts back to the sender.** On a LAN a broadcast reaches its sender too, and the lobby relies on
  it: a colour pick, the host's included, is a broadcast request the host must hear ([A joiner taking an AI's lobby
  colour](../maps-and-lobby/lobby-colours.md)). Send a copy of each lobby broadcast back to the launcher at `127.0.0.1`
  (a local copy to its own port, not the network), or the host's colour picks revert after a few seconds. Faction picks
  escape it, because the host applies those directly.
- **The host runs the match.** As in any LAN game ([LAN games](lan-games.md)), the host's machine simulates for
  everyone, so if the host leaves, the match ends.

## How it was verified

- **The LAN protocol:** the launcher's own log line for each message it handles, in LAN games.
- **Steam:** a test DLL on two machines with different Steam accounts created, tagged, found and joined a lobby, and
  sent messages both ways on its own channels, on one network and across two separate networks.
- **Played:** matches across two networks with the host on either side, and a three-player game with AI, each with
  no match packets lost. The base game's browser on an unmodded copy listed its own online games and not the mod's.
- **Relay-only:** with ICE off, both players' route checks showed every session relayed and none direct, and a packet
  capture found the game's traffic going only to Valve relay addresses (checked against Steam's published relay
  list, `ISteamApps/GetSDRConfig`).
- **The base game's online play:** one packet capture of a vanilla online match.
- **The loop-back:** without it, the host's colour picks over online play revert after a few seconds; with it,
  they hold and swap with the AI holding the colour, on both players' screens.
- **Unproven:** two players on one local network with relay-only (Steam should relay them like any other pair); a
  Steam invite into the mod's game, which needs its own handling because the launcher's invite is for its own
  lobbies; more than three human players in one match.

> [!TIP]
> **In Tiberian Factions**
>
> TIBERIAN FACTIONS ONLINE on the main menu opens a copy of the launcher's LAN Join screen run by the mod: the open
> games with their map, preview and players, which of the host's add-ons this player has, private games with a
> four-digit code, and Workshop map downloads. Host and Join hand the player to the launcher's own LAN lobby,
> retitled, so factions, teams, maps and Start are the game's own. Every game is relay-only, and online play is
> Tiberian Factions and its add-ons only.
