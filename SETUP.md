# Set up Broadlink Connect with the Broadlink Helper

> The latest version of this guide is at **[qaemdev.com/guides/broadlink-connect-setup](https://qaemdev.com/guides/broadlink-connect-setup)**.

Broadlink Connect puts the remotes you already have on the XENEON EDGE. A Broadlink device learns the buttons of your TV, air conditioner or fan remote, and the widget lays them out as a remote pad, chains them into macros and switches your Broadlink smart plugs. The widget reaches your Broadlink devices through the Broadlink Helper, a free app for your PC, and everything stays on your own network.

Widgets you imported before the helpers came out may still say **Qaem Hub** in their messages; they mean this helper.

## Before you start

> **What you need**
>
> - **A CORSAIR XENEON EDGE with iCUE 5.45 or newer, on Windows.**
> - **The Broadlink Helper**, QaemDev's free helper app. Step 1 installs it.
> - **A Broadlink RM mini, RM4 or RM pro** (for remotes) **or a Broadlink SP plug**, set up on your Wi-Fi with the Broadlink app.
> - **Your PC on the same network** as the Broadlink device.

## Step 1: Install the Broadlink Helper

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. Do the same for a "… Module" app from qaemdev.com. The installer refuses to run while either is installed.
2. Download the latest **Broadlink Helper** installer (`.msi`) from [Releases](https://github.com/QaemAlManasif/broadlink-helper/releases/latest).
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart.

> **Expect a SmartScreen warning**
>
> The installer isn't code-signed yet, so Windows may say **Windows protected your PC**. Choose **More info**, then **Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published there.

The helper finds your Broadlink devices on your network, talks to them and keeps your learned codes. It starts with Windows and runs in the background, with no window and no tray icon: open **Broadlink Helper** from the Start menu to see whether it's running, reset the widgets you allowed, or quit it.

If you used Broadlink Connect before, your learned buttons and settings carry over: they live in `%LOCALAPPDATA%\QaemHub\data\broadlink`, and the helper uses the same folder.

## Step 2: Get and import the widget

1. Get the `.icuewidget` file from the Elgato Marketplace. If you bought it on qaemdev.com, download it from [Account → Downloads](https://qaemdev.com/account/downloads). The [Broadlink Connect page](https://qaemdev.com/products/broadlink-connect) links to both.
2. Double-click the file. iCUE picks it up and imports it.
3. If nothing happens, open iCUE, go to the **Widgets** panel, use the **+** button and choose the file.

## Step 3: Place it and pick its Widget type

Open your EDGE's layout in iCUE and drag **Broadlink Connect** onto it. Every layout fits any tile size, landscape or portrait.

In the widget's settings beside the layout, choose a **Widget type**:

| Widget type | What it shows |
| --- | --- |
| Remote | A pad of learned buttons and macros. |
| Devices | Your plugs, sensors and remotes as cards. |
| Big button | One button, macro or plug, as large as the tile. |
| Sensor | Temperature and humidity from one Broadlink sensor. |

Add the widget more than once to give each copy its own job.

## Step 4: Let it find your Broadlink devices

There's no account and no sign-in. The widget looks for Broadlink devices on your network by itself, showing **Looking for Broadlink devices…** while it does.

1. Tap the gear on the widget and open **Devices** to see what it found.
2. If a device isn't listed, type its IPv4 address (such as `192.168.1.40`) under **Not listed?** and tap **Add**. The Broadlink app or your router shows the address.
3. Tap **Look again** to search once more.

New devices have to be set up in the Broadlink app first. After that they appear here by themselves.

> **Turn off Lock device**
>
> The Broadlink app can lock a device so that nothing else on your network can use it. A locked device refuses everything except the Broadlink app. In the Broadlink app, open the device, then its settings, and turn **Lock device** off. The widget says when a device is still locked.

## Step 5: Allow the widget

The first time the widget connects, a small window from the Broadlink Helper asks whether **Broadlink Connect** may use your Broadlink devices, with a 4-digit code. The widget shows its code too.

1. Check that the two codes match.
2. Click **Allow**.

You do this once: copies of the same widget share the approval.

> **iCUE 5.51 and newer**
>
> If iCUE asks, allow the widget to reach `127.0.0.1` under **Settings → Widget Access** in iCUE. That's the Broadlink Helper on your own PC.

## Learn your first button

Learning copies a button from your real remote. Have the remote and the Broadlink device close together.

### Step 1: Open Learn a button

Tap the gear on the widget. On the **Buttons** tab, tap **Learn a button**.

### Step 2: Describe the button

1. **Name** it, such as *TV power*.
2. Give it a **Room**, such as *Living room*, if you want to group it. See [Rooms](#rooms).
3. Pick an **Icon** (more than 30, or leave it to guess from the name) and a **Colour** if you like.
4. Under **Learn with**, pick the Broadlink device to learn with.
5. On an RM pro, choose the **Kind**: **Infrared** for most TVs, air conditioners, fans, soundbars and projectors, or **Radio (433 MHz)** for RF remotes such as some blinds, fans and doorbells.

### Step 3: Capture the code

**Infrared.** Point your remote at the Broadlink, tap **Start learning**, then press the button on your remote once.

**Radio.** Tap **Start learning**, then hold the remote's button down near the Broadlink until the widget says **Found it**. Let go, then press the button once, briefly.

The widget shows **Got it** when the code arrives. If nothing comes in, tap **Try again**.

### Step 4: Try it, then save

Tap **Try it** to send the code once, then **Save**. **Learn again** captures it afresh if the device didn't react.

> **Trying sends the code for real**
>
> **Try it** works exactly like the button: your TV or air conditioner will react.

To change a saved button later, tap it in the **Buttons** tab and use its gear: you can rename it, change its room, icon and colour, learn it again or delete it. Deleting asks for a second tap.

## Lay out the remote

In the **Buttons** tab, tap buttons in the order you want them on this copy. With none picked, a Remote shows every button (of its room). **Add a gap** leaves an empty space, and **Clear** goes back to showing everything.

In the **Layout** tab, set the **Columns** (or leave them on Auto), the key shape (**Rounded**, **Round** or **Pills**) and the key size. Big button has its own shapes: **Circle**, **Square**, **Pill** or **Whole tile**.

## Macros

A macro presses several buttons in a row, with the waits you choose. "Movie night" might turn the TV on, switch to HDMI and turn the lamp off.

1. In the **Buttons** tab, tap **New macro**.
2. Name it, and give it a room, an icon and a colour if you like.
3. Tap **Add a step** and pick a learned button, or a plug's on, off or switch. Set how long to wait after it, from 0 to 60 seconds.
4. Add up to 20 steps, then tap **Save**.

A macro sits on a Remote or a Big button like any other button.

## Rooms

Give buttons and macros a room when you learn or edit them. Then, in the **Layout** tab of a Remote copy, set **Room** to one of them: that copy shows only that room's buttons, with the **Title** you choose. Put the living room's TV on one tile and the bedroom's air conditioner on another. **Every room** shows them all.

## Plugs and sensors

- **Smart plugs.** Broadlink SP plugs switch on and off from the Devices and Big button types, with live power use on models that measure it. The MP1 strip's four sockets each get their own switch.
- **Sensors.** Temperature and humidity come from an RM4 with its sensor cable, an RM pro, or an e-Sensor, which also shows air quality, light and noise. **Temperature in °F** is in the Layout settings.

## What it can access

Broadlink Connect talks to the Broadlink devices on your local network, using Broadlink's local protocol. There's no Broadlink account and no cloud: nothing goes through Broadlink's or QaemDev's servers. Learned codes are kept by the Broadlink Helper on your PC and never leave it. The widget talks only to the helper on `127.0.0.1`, and only widgets you allow can use your devices.

## Good to know

- **Settings in two places.** Widget type, density, key shape, icons, names, states, text size and colours are also in iCUE's widget settings, and the two stay in step. Learning, macros and devices are only in the widget's own settings.
- **A button's own colour** wins over the widget's accent.
- **Coming from the Broadlink Connect Stream Deck plugin?** If its codes are on this PC, **Import from Broadlink Connect** in the **Devices** tab brings them in.

## Troubleshooting

### "Qaem Hub isn't running"

The Broadlink Helper isn't running. Open **Broadlink Helper** from the Start menu to start it. If it isn't installed, install it as in Step 1.

### "Turn on Broadlink in Qaem Hub"

The widget can't find the Broadlink Helper. Install it as in Step 1, or open it from the Start menu if it's installed but not running.

### "Not allowed"

The helper was told no, or nobody answered in time. If nobody answered, tap **Ask again** and click **Allow** in the helper's window. If it was denied, open **Broadlink Helper** from the Start menu and reset the allowed widgets, so the widget asks again.

### "No Broadlink devices found"

- Check that the device is set up in the Broadlink app and on the same network as your PC.
- Tap **Look again**, or **Add by address** and type the device's IPv4 address.
- "No Broadlink device answered at …" means nothing replied at that address. Check the address in the Broadlink app or your router: it can change when the device reconnects.

### "… is locked in the Broadlink app"

Open the device in the Broadlink app, then its settings, and turn **Lock device** off. Then tap **Look again**.

### "Nothing came in" while learning

- Point the remote straight at the Broadlink, close to it, and press the button once.
- For a radio remote, "No RF signal found" means the sweep didn't pick it up: hold the button down near the Broadlink until it's found, then press it once, briefly.
- An RM mini learns infrared only. Radio needs an RM pro.

### A saved button doesn't work

Tap the button's gear in the **Buttons** tab and choose **Learn it again**. Some remotes need the button pressed briefly; others need it pointed straight at the Broadlink.

### "The Broadlink device didn't answer"

The device is offline or moved to a new address. Check that it's powered and on your Wi-Fi, then tap **Look again** in **Devices**.
