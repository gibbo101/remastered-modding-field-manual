---
title: A joiner taking an AI's lobby colour
description: In a LAN lobby only the host can take a colour an AI holds; a joiner's pick reverts. The host's launcher decides every colour change, in one handler, and a 35-byte patch to its check lets anyone swap with an AI while another human's colour stays refused. The colour message's layout, the rule, and the patch.
tags: [lobby, lan, multiplayer, colours, clientg, code-patch, advanced]
holds_for: Steam build 21590013
clientg_version: 1.153 (745903)
clientg_sha256: d405ed389548be51c67740bb6309de10a5f02bdfc86324a10c9ad3b663c08897
status: verified
unproven: [the patch in online play built on the LAN lobby (the same handler serves it; only a LAN game was tested with the patch), the patch with the +0x274 lobby flag clear (read from the code, not played)]
---

> [!NOTE]
> EA has not endorsed and does not support this product.

# A joiner taking an AI's lobby colour

## When you need this

When your mod has LAN games, or [online play built on the LAN lobby](../engine/online-play-for-a-mod.md), and joiners
pick colours. In a stock lobby a joiner who picks a colour an AI holds sees the pick flash and revert, while the host
can take the same colour and swap with the AI. Players report it as a bug. A mod happy with the stock rule, or with
no multiplayer, doesn't need this page.

> [!WARNING]
> **Fragile: this rewrites the running launcher's machine code.**
>
> - **Verified against:** `ClientG.exe` version 1.153 (745903), 34,797,928 bytes, SHA-256
>   `d405ed389548be51c67740bb6309de10a5f02bdfc86324a10c9ad3b663c08897` (Steam build 21590013).
> - **What it depends on:** 35 bytes of the LAN lobby's colour handler at `0x79D0F8`, the registers at that point,
>   and the AI flag at `+0x5C` of the lobby's player record.
> - **How it fails if the client changes:** the stock bytes don't match, the patch writes nothing, and the stock rule
>   stays. A joiner's pick of an AI's colour reverts, as it always has.
> - **Rules:** compare all 35 stock bytes before writing, and write once, when the launcher loads your DLL. The
>   general rules for launcher code patches are on
>   [Patching the launcher's code from your DLL](../clientg-ram/patching-the-launchers-code.md).

**Holds for:** the client in the box above. EA has stopped patching the game and archived the source in January
2025, so the build should stay put, but check the hash before trusting any address.

## How a colour change works

- **The host's launcher decides every colour change.** A player's pick, the host's own included, goes out as a
  `BC_PLAYER_COLOR_MESSAGE` broadcast. The host applies it and broadcasts the lobby, or refuses it by broadcasting
  the lobby unchanged, and the pick reverts on every screen. Since the host must hear its own requests, online play
  has to loop its broadcasts back to it (see the Traps on
  [Online play for a mod](../engine/online-play-for-a-mod.md#traps)).
- **The message.** A 91-byte datagram carrying a bitstream read least significant bit first. Counted from the
  datagram's first bit, the host's, the requester's and the target's Steam IDs start at bits 499, 563 and 627, then
  the colour: 0 to 7, for yellow,
  cyan, red, green, orange, blue, purple and pink. The target is the player whose colour changes, normally the
  requester.
- **The rule.** `LANMultiplayerManagerClass`'s handler (`0x79CFD0`) first refuses a non-host's request to change
  another player's colour while a lobby flag (the manager's byte at `+0x274`) is set. A free colour then goes to the
  target. A colour another player holds swaps with its holder only when the requester is the host: the holder takes
  the target's old colour.
- **The player entries** are the lobby records described on
  [Per-AI lobby difficulty](per-ai-lobby-difficulty.md): 168 bytes each, colour at `+0x68`, the AI flag at `+0x5C`.

## The patch

At `0x79D0F8` the handler has found that another player holds the colour. `ecx` points at the holder's colour field
(`+0x68` of its record), `edx` at the target's record, and `ebx` is free. The stock bytes refuse unless the
requester is the host, then write the target's colour into the holder's record and carry on at `0x79D11B`, where the
launcher's own code sets the target's colour and broadcasts the lobby.

The patch swaps when the holder is an AI, and otherwise keeps the host test, so another human's colour stays
refused:

```
stock  8B 4D F8 39 4D F4 75 34 8B 4D 08 3B 4D E4 75 2C 8B 9F F0 01 00 00 69 C8 A8 00 00 00 8B 42 68 89 44 19 68

patch  80 79 F4 00        cmp byte [ecx-0Ch], 0     ; the holder's AI flag (+0x5C)
       75 10              jne swap
       8B 5D F8           mov ebx, [ebp-8]          ; the stock host test, in ebx
       39 5D F4           cmp [ebp-0Ch], ebx
       75 2E              jne refuse
       8B 5D 08           mov ebx, [ebp+8]
       3B 5D E4           cmp ebx, [ebp-1Ch]
       75 26              jne refuse
swap:  8B 42 68           mov eax, [edx+68h]        ; the target's colour
       89 01              mov [ecx], eax            ; into the holder's record
       EB 06              jmp 0x79D11B
       90 90 90 90 90 90
```

Both refusal jumps land where the stock ones did. The patch needs no cave and calls nothing in your DLL. ClientG
loads the mod's DLL at its own start-up on every machine, so the patch goes in everywhere; only the host's copy
matters, as only the host handles colour requests.

The base game's Steam-lobby handler (`CoordinatorMultiplayerManagerClass`) has the same rule in its own code. LAN
games, and online play built on the LAN lobby, never use it.

## How it was verified

- **The rule:** the handler read from `ClientG.exe`'s code, and a log of every lobby datagram the launcher sent or
  received. A joiner's request for an AI's colour reached the host in about 27 ms, and the launcher logged handling
  it and applied nothing. A colour freed by kicking an AI held when the joiner picked it. The same in a LAN game
  and over online play, so the revert is the launcher's rule, not the network.
- **The message:** its bit offsets and colour order read from the logged datagrams against the lobby's screens.
- **The patch:** a LAN game under Proton on Linux, with a Steam Deck joining. The joiner took an AI's cyan and the
  two swapped, holding on both screens; the joiner's pick of the host's yellow was refused, with its request logged
  on the joiner's machine.
- **Unproven:** the patch in online play built on the LAN lobby (the same handler serves it, but only a LAN game was
  played with the patch), and the patch with the lobby flag above clear (read from the code, not played).

> [!TIP]
> **In Tiberian Factions**
>
> TF patches the check on every machine when the launcher loads its DLL. In a LAN lobby a joiner takes an AI's colour
> and the two swap; another player's colour is refused, as in the base game. TF treats
> it as a fix, so there's no setting for it.
