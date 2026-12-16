# QuickDrop

Send files between phones over Wi-Fi, straight from the browser. No app, no account, and your files are never uploaded to a server.

Made by [@apoorvarshneya](https://github.com/apoorvarshneya). Inspired by AirDrop and Quick Share. It runs in any modern browser, so it helps when a phone can't use them. It is not affiliated with Apple or Google.

## Features

- Android to iPhone (and any other mix of modern browsers)
- Multiple files, with a queue you can add to while sending
- Files over 4 GB: the receiver writes to disk as data arrives, so memory doesn't run out
- Live speed, time left, and a badge showing whether the link is direct
- Pair with a 6-digit code or by scanning a QR code

## Use it

1. Host `index.html` over **HTTPS**. The easiest way is GitHub Pages: *Settings → Pages → Deploy from branch → main / root*.
2. Connect both phones to the same Wi-Fi and open the page on both.
3. Sender: tap **Send**. Receiver: tap **Receive** and type the code, or scan the QR with the camera.
4. Sender: tap **Add files**. Receiver: tap **Save** on each file, or **Save all**.

Keep both screens on and the browser in front while a transfer runs.

## How it works

```mermaid
flowchart TD
    A["Sender opens the page and taps Send"] --> B["Page makes a 6-digit code and a QR"]
    B --> C["Receiver scans the QR or types the code"]
    C --> D["Both browsers meet through the PeerJS signaling server"]
    D --> E["They swap connection details: tiny messages, no files"]
    E --> F{"Can the phones reach each other?"}
    F -- "Yes, same Wi-Fi" --> G["Direct WebRTC data channel, encrypted"]
    F -- "No, blocked or different network" --> H["Connection fails, nothing is relayed"]
    G --> I["Sender reads the file in 1 MB blocks"]
    I --> J["Blocks are cut into 64 KB chunks"]
    J --> K{"Send buffer above 4 MB?"}
    K -- "Yes" --> L["Wait a few ms"]
    L --> K
    K -- "No" --> M["Send chunk over the data channel"]
    M --> N["Receiver streams chunks to disk with OPFS"]
    N --> O["File is complete: Save or Share"]
```

- **Signaling** only passes connection details. The default is the free PeerJS cloud server, and you can run your own.
- **STUN** (`stun.l.google.com`) only helps the phones find each other's addresses. No TURN relay is used, so data never passes through a third party.
- **Pairing** uses a random 6-digit code. The sender accepts one receiver only.

## What limits the speed

| Limit | Why it matters | What to do |
|---|---|---|
| Wi-Fi band | 2.4 GHz is much slower than 5 GHz | Join the 5 GHz network on both phones |
| Distance and walls | Weak signal lowers the link rate | Sit close to the router, same room |
| Going through the router | Both phones send and receive through the router, so each file uses the radio twice | Use the Android hotspot: the iPhone joins it and the data goes directly |
| Other traffic | Wi-Fi airtime is shared | Pause downloads, backups and video |
| Browser data channel | WebRTC adds encryption and its own congestion control, so it usually tops out below the raw Wi-Fi speed | Nothing to fix; expect roughly 10 to 30 MB/s on good Wi-Fi (typical, not guaranteed) |
| Phone power saving | Low Power Mode and battery saver can slow Wi-Fi and the CPU | Turn them off, and keep the screen on |
| Storage speed | Slow SD cards or cloud-only files (not yet downloaded) slow the sender | Send files stored on the phone itself |
| Router settings | Guest networks and client isolation block or slow phone-to-phone traffic | Use the main network |

```mermaid
flowchart TD
    S["Transfer is slow"] --> Q1{"Badge says Direct Wi-Fi link?"}
    Q1 -- "No" --> A1["Use the same main Wi-Fi, or the Android hotspot"]
    Q1 -- "Yes" --> Q2{"Speed under 5 MB/s?"}
    Q2 -- "Yes" --> A2["Switch to 5 GHz, move closer, pause other traffic, turn off Low Power Mode"]
    Q2 -- "No" --> A3["Near the browser limit: try the hotspot, or Quick Share with AirDrop if your phone supports it"]
```

## Requirements and limits

- HTTPS hosting, and internet on both phones for the first few seconds (to connect)
- Safari on iOS 15.2 or newer, or a recent Chrome on Android
- Older browsers without disk streaming fall back to memory, where very large files may fail
- A transfer stops if a screen locks or the browser goes to the background

## Settings in `index.html`

| Constant | Default | Meaning |
|---|---|---|
| `PREFIX` | `quickdrop-7f3k-` | Change it to something unique so your codes don't clash with other users |
| `CHUNK` | 64 KB | Size of each message |
| `READ` | 1 MB | How much of the file is read at once |
| `HIGH` | 4 MB | Sender pauses when this much is waiting to be sent |

## Credits

Built with [PeerJS](https://peerjs.com) and [qrcodejs](https://github.com/davidshimjs/qrcodejs).
