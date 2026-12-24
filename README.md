# Homelab Schematic Prompt Builder

Describe your home network in a form and get a prompt that any AI chat can turn into an SVG diagram.

It asks for the connections, not just the devices, because that's where AI diagrams usually go wrong. You also get a wiring checklist, so you can check what the AI drew against what you told it.

There's a [version to try on my blog](https://selfhostedhome.co.uk/schematic-prompt-builder/). This one is for running yourself, and has a few extras.

![Example diagram made from the built-in example network](example.png)

*Drawn by Claude from the built-in example, using the "Neon dark, detailed devices" style. This was its first attempt. Results vary a lot between AIs and from run to run, so check yours against the wiring checklist.*

## What it does

- Builds a prompt, a wiring checklist and a YAML description of your network
- Covers routers, switches, servers, Pis, VMs, disks, WiFi clients, VPN tunnels, and NFS or SMB shares
- Warns you about loose ends, such as two devices on one IP address or a device connected to nothing
- Shows link speed by line width, if you add speeds
- Hides your details if you want: names and IP addresses are swapped for stand-ins, with a private list of who is who
- Saves your network to a file, and loads it again
- Loads a device list from [NetScan](https://github.com/SelfHostedHomeUK/netscanuk-app), which finds what's on your LAN and saves you typing it in

The wiring comes from your data. The layout is up to the AI, and varies with your network and which AI you use. There's no guarantee, so check the result against the list.

## Run it

**Without Docker:** download `index.html` and open it in a browser. That's the whole tool.

**With Docker:**

```bash
git clone https://github.com/SelfHostedHomeUK/homelab-schematic-prompt-builder.git
cd homelab-schematic-prompt-builder
docker compose up -d --build
```

Then open `http://your-server:8085`. If that port is taken, change `8085` in `compose.yaml`.

**To update:**

```bash
git pull
docker compose up -d --build
```

## Your data

Everything stays in your browser. There's no account, database or tracking, and the page's security policy blocks it from making outside requests.

- Your network is remembered in the browser you typed it into, for that address only. Use **Save to file** to back it up or move it.
- Saved files always hold your real details, even with **Hide my details** ticked.
- **Hide my details** leaves device types, disk sizes, operating systems and services in the prompt. Have a read through before you paste it anywhere.
- Once you paste the prompt into an AI chat, that provider has it.

## Changing it

It's one HTML file with no build step and no dependencies. The device types, services and diagram styles are plain lists near the top of the script: `TYPES`, `SERVICES` and `STYLES`.

## See also

If you'd rather draw the diagram yourself, [homelab-diagram](https://github.com/Goblinmine/homelab-diagram) is a full drag-and-drop editor. Showing link speed by line width and hiding private details were both inspired by it.

## Licence

[MIT](LICENSE)
