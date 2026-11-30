# AntapexAI Desktop: run AI locally on your Windows laptop

**AntapexAI Desktop** is a free local AI app for Windows. It runs AI models on your own laptop: chat with Qwen3-4B, create and edit images, ask questions about photos, estimate calories from food photos and run agents. No account, no cloud service.

It pairs with the **AntapexAI Android app** ([Google Play](https://play.google.com/store/apps/details?id=com.antapexai.app)), a private offline AI chat app for your phone. Once paired, your phone can use the laptop's bigger models over your home Wi-Fi or a USB cable, and your chats sync between the two. Everything stays on your own devices.

[**Download for Windows**](https://github.com/codeAxee/antapexai/releases/latest/download/AntapexAI-Desktop-x64-setup.exe) · [All releases](https://github.com/codeAxee/antapexai/releases/latest) · [Get the Android app](https://play.google.com/store/apps/details?id=com.antapexai.app) · [Website](https://codeaxee.github.io/antapexai/) · [Privacy policy](https://codeaxee.github.io/antapex/)

> macOS and Linux: coming soon. They are built but not yet tested, so there are no downloads for them yet.

## Contents

- [Screenshots and walkthroughs](#screenshots-and-walkthroughs)
- [Features](#features)
- [Download and install](#download-and-install)
- [First run: choose a model](#first-run-choose-a-model)
- [Pair your phone](#pair-your-phone)
- [How sync and privacy work](#how-sync-and-privacy-work)
- [Terminal command](#terminal-command-antapax)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Licences and data sources](#licences-and-data-sources)

## Screenshots and walkthroughs

| Images on your laptop | Agents |
|---|---|
| ![AntapexAI Desktop Images page with a gallery of generated lighthouse paintings](img/antapexai-desktop-image-generator-windows.webp) | ![AntapexAI Desktop Agents page: Calories from a photo, Ask about a photo, Receipts and expenses, Daily summary](img/antapexai-desktop-ai-agents-windows.webp) |

| Phone chatting with the laptop's model | Offline chat on the phone | Image made on the laptop, shown on the phone |
|---|---|---|
| <img src="img/antapexai-android-chat-using-laptop-model.webp" width="240" alt="AntapexAI Android app answering with Qwen3 4B running on the paired laptop"> | <img src="img/antapexai-offline-ai-chat-android.webp" width="240" alt="AntapexAI Android app chatting offline with an on-device model"> | <img src="img/antapexai-android-image-generation.webp" width="240" alt="AntapexAI Android Images tab with a generated picture of a red fox"> |

Short walkthroughs, made from real screenshots of the apps (no sound). Click a picture to open the MP4.

| | |
|---|---|
| [![Walkthrough: chat and ask about a photo on AntapexAI Desktop](media/antapexai-desktop-chat-and-photo-question-poster.jpg)](media/antapexai-desktop-chat-and-photo-question.mp4) **Chat and ask about a photo** (14 s) | [![Walkthrough: create images on your laptop](media/antapexai-desktop-image-generator-poster.jpg)](media/antapexai-desktop-image-generator.mp4) **Create and edit images** (18 s) |
| [![Walkthrough: pair your phone with your laptop](media/antapexai-pair-phone-with-laptop-poster.jpg)](media/antapexai-pair-phone-with-laptop.mp4) **Pair your phone** (18 s) | [![Walkthrough: calories from a food photo](media/antapexai-calories-from-food-photo-poster.jpg)](media/antapexai-calories-from-food-photo.mp4) **Calories from a food photo** (18 s) |

## Features

| | |
|---|---|
| **Chat** | Chat with Qwen3-4B (or another model you choose) running on your laptop. Replies stream as they are written. |
| **Images and edit** | Describe a picture and generate it locally. Open any picture in the viewer (zoom, copy, save) or **Edit** it by describing the change; the original is kept. Generated pictures carry a small AntapexAI mark and are labelled as AI-generated in their metadata. |
| **Photo and document questions** | Ask a question about a photo or a document (including text in Urdu or other scripts). The laptop's vision model answers. |
| **Calories and nutrition** | Photograph a meal for an estimate of calories, protein, carbs and fat. Set your own daily goals and see what is left today. Estimates only, not medical advice; real values often differ by 30–50 %. |
| **Agents** | Ready-made agents that run with your local models: **Ask** (photo or document question), **Receipts** (merchant, items, total and a category, added to your monthly expenses), **Daily summary** (what you ate, your chats and expenses today; run it now or on a schedule). |
| **Models manager** | See your graphics card and memory, which models fit your PC, their size and licence. Download, pause and resume, test-load, switch or remove models, or import your own GGUF file. |
| **Devices** | Pair phones with a QR code and a 6-digit code. Rename them, make a phone a guest, or remove it. |
| **From phones** | Chats from your paired phones show up in the chat list under **From phones**. You can continue them on the laptop and the reply syncs back to the phone. |
| **Hide and app lock** | Hide a chat, or all chats from one phone, on the laptop only (nothing is deleted). Turn on an app lock with a PIN for the app, phone chats and hidden chats. |
| **Terminal command** | `antapax` gives you chat, history and resume in any terminal. |

## Download and install

### Windows

1. Download [AntapexAI-Desktop-x64-setup.exe](https://github.com/codeAxee/antapexai/releases/latest/download/AntapexAI-Desktop-x64-setup.exe) from the [latest release](https://github.com/codeAxee/antapexai/releases/latest).
2. Open it. The installer is **not code-signed yet**, so Windows SmartScreen may show **"Windows protected your PC"**. Click **More info**, then **Run anyway**. Only download the installer from this repository's Releases page or from the website.
3. Windows may ask once (UAC) to add a firewall rule. It allows phones on your **Private** (home) network to reach the app and is removed when you uninstall.
4. Start **AntapexAI** from the Start menu. It also lives in the system tray.

**System requirements**

| | |
|---|---|
| System | Windows 10 or 11, 64-bit |
| Memory | 8 GB RAM minimum, 16 GB recommended |
| Graphics | A GPU helps (any Vulkan GPU) but isn't required |
| Disk | About 3–10 GB free for models |

### macOS and Linux

Coming soon. Builds exist but have not been tested on real hardware yet, so they are not published.

## First run: choose a model

1. Open **Models**. The top card shows your PC's graphics card, free graphics memory and RAM.
2. Under **Get more models**, each model is labelled **Fits on this PC** or **Partly on GPU** (slower), with its size and licence.
3. Click **Download** and accept the licence. Downloads resume if they are paused or interrupted, and every file is checked (SHA-256) before it is used.
4. Click **Use** to make it the active chat model, then open **Chat**.
5. For pictures, download an image model (for example DreamShaper LCM) and open **Images**. For photo questions and calories, download a vision model (for example Qwen3-VL). Agents switch to an installed vision model when they need one.

If the chat screen says "No chat model yet", pick one on the Models screen.

## Pair your phone

You need the [AntapexAI Android app](https://play.google.com/store/apps/details?id=com.antapexai.app) and both devices on the same home Wi-Fi, or a USB cable.

1. **Laptop:** open **Devices → Add phone**. A QR code is shown (and a short code for manual entry).
2. **Phone:** open AntapexAI → **Settings → Laptop & devices** and tap **Scan QR code**.
3. **Both:** the phone and the laptop show the **same 6-digit code**. Only continue if they match.
4. **Laptop:** choose the role (**Owner** or **Guest**) and click **Approve**.
5. Done. The phone now shows **Laptop** next to the model name and uses the laptop's models when it can reach it. When it can't, it falls back to the model on the phone.

```mermaid
sequenceDiagram
    participant P as Android phone (AntapexAI app)
    participant L as Windows laptop (AntapexAI Desktop)
    Note over L: Devices, Add phone: shows a QR code
    P->>L: Scan the QR code, send a pairing request (home Wi-Fi or USB)
    Note over P,L: Both screens show the same 6-digit code
    L->>P: You click Approve: the phone is paired
    P->>L: Chat, images, photo questions, agents (encrypted)
    L-->>P: Replies from the laptop's local models
    Note over P,L: Direct connection, no server in between
```

There is no server in the middle. The phone talks directly to your laptop.

## How sync and privacy work

- **Local only.** Models run on your laptop or your phone. There is no account and no AntapexAI server.
- **Encrypted.** The phone pins the laptop's certificate during pairing, and all phone-laptop traffic is encrypted. The laptop's database is encrypted at rest, with its key protected by Windows.
- **Sync.** Chats, meals and agent results sync between your phone and laptop when they can reach each other. Edits made offline are merged later.
- **Each phone is private.** One phone can't see another phone's chats. An owner phone can turn off **Show my chats on the laptop**.
- **Owner and guest.** Owner phones can use everything. Guest phones can chat, make images and sync, but can't share chats or run agents, have a daily limit, and their chats are never shown on the laptop.
- **Sharing.** Share a chat with another paired phone or the laptop as **read** (read-only, can be revoked) or as a **copy**.
- **Removing a phone** cuts it off immediately and cancels its jobs; you choose whether its data on the laptop is kept or deleted.
- **Meal photos** are deleted after analysis unless you turn on "Keep photos".

Read the full [privacy policy](https://codeaxee.github.io/antapex/).

## Terminal command (`antapax`)

The installer adds `antapax` to your user PATH (no admin needed). Open a **new** terminal after installing. Settings → **Terminal command** can repair or remove it.

```text
antapax new                  start a new chat in the terminal (same as plain `antapax`)
antapax history              all chats, newest first: this PC, your phones, images, meals, agents
antapax resume <id>          continue a chat (a unique start of the ID is enough); no ID = pick one
antapax -c                   continue the most recent chat
```

Examples:

```powershell
antapax new
antapax history --phone "My phone" --kind chat --limit 20
antapax history --search lahore
antapax resume 01a2242e
antapax -c
"Say hello in Urdu, one line." | antapax new
Get-Content notes.txt | antapax run "summarise"
antapax image "a fox in the snow" -o fox.png
```

`history` follows the app's privacy rules: guest phones' chats are never listed, hidden chats only appear with `--hidden`, and if the app lock is on, the terminal asks for your PIN first. When you continue a phone's chat in the terminal, your messages sync back to that phone.

## Troubleshooting

**The phone can't find the laptop**
- Put both on the **same Wi-Fi**. Guest networks and some routers block devices from seeing each other.
- In Windows, set the Wi-Fi network to **Private** (Settings → Network & internet → Wi-Fi → your network → Network profile type → Private). AntapexAI ignores networks marked Public.
- Allow the firewall prompt during install. If you skipped it, reinstall to add the rule again.
- Use **USB** instead: connect the phone with a cable and turn on **USB tethering** on the phone, then pair again.
- VPNs on either device can get in the way. Try with the VPN off.

**"Partly on GPU" or slow replies (GPU memory)**
- The Models screen shows how much graphics memory a model needs. Pick a smaller model, or one marked **Fits on this PC**.
- Image generation and chat share the GPU; the chat model is paused while images are made and comes back afterwards.
- Close other programs that use the GPU (games, video editors).
- Without a GPU, everything still works on the CPU, only slower.

**Low disk space**
- Models take about 3–10 GB. Remove models you don't use on the Models screen.
- Settings → **Storage** can move models, images or app data to another drive; the files are copied, checked and only then removed from the old place.

**Windows protected your PC**
- Click **More info → Run anyway**. The installer isn't code-signed yet.

## FAQ

**Is it free?** Yes. AntapexAI Desktop is a free download, and the Android app is free on Google Play.

**Does it need the internet?** Only to download the app and models. After that, chat, images, photo questions and agents run offline on your laptop.

**Do I need the phone app?** No. The desktop app works on its own. The phone app is optional.

**Which phones work?** Android phones through Google Play. There is no iPhone app.

**Is my data sent anywhere?** No. There is no AntapexAI server. Your phone and laptop talk to each other directly.

**Is the calorie count accurate?** It is an estimate from a photo and can be 30–50 % off (hidden oil, portion size). It is not medical advice. You can correct portions after analysis.

## Licences and data sources

- **Food data:** [USDA FoodData Central](https://fdc.nal.usda.gov/) (SR Legacy and FNDDS), released under CC0 1.0 (public domain).
- **Curated dishes:** built from USDA FNDDS (CC0) and the UK Composition of Foods Integrated Dataset (CoFID) 2021. Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
- **Models:** each model has its own licence (for example Apache-2.0 or MIT). The licence is shown in the app before download and on the Models screen.
- **Engines:** chat runs on [llama.cpp](https://github.com/ggml-org/llama.cpp), images on [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp).

---

[Website](https://codeaxee.github.io/antapexai/) · [Desktop app page](https://codeaxee.github.io/antapexai/desktop/) · [Google Play](https://play.google.com/store/apps/details?id=com.antapexai.app) · [Privacy policy](https://codeaxee.github.io/antapex/) · [Releases](https://github.com/codeAxee/antapexai/releases/latest)
