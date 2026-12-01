# Smart Mirror with Home Assistant
Step-by-step guide to creating a smart mirror with Home Assistant. This guide is not complete yet.

## Table of Contents

- [Intro](#intro)
- [Hardware](#hardware)
- [Kiosk Mode Setup](#kiosk-mode-setup)
  - [OS](#os)
  - [Set Up the OS](#set-up-the-os)
  - [Additional Software Packages and Settings](#additional-software-packages-and-settings)
- [Turn the Monitor On/Off Based on Movement](#turn-the-monitor-onoff-based-on-movement)
  - [Hardware](#hardware-1)
  - [Required Files](#required-files)
  - [Autostart](#autostart)
  - [X Server Crashes After Changing the Hostname](#x-server-crashes-after-changing-the-hostname)
- [Smart Mirror Dashboard Setup](#smart-mirror-dashboard-setup)
  - [Basics](#basics)
  - [Advanced Setup](#advanced-setup)
- [Summary](#summary)

## Intro
I had the idea to replace my old smart mirror, which was built with Magic Mirror. Do not get me wrong: Magic Mirror is a really great solution, but it was hard for me to maintain both software stacks.

I have tried a lot of ways to create a simple and efficient kiosk mode with a Raspberry Pi Zero 2. The following instructions summarize the issues I encountered and their solutions.

Do not be afraid of the `long` text. Most of it is copying and pasting, plus some configuration :-)

A helpful addition can be found here: [freequenzart/img-frame](https://github.com/freequenzart/img-frame). It automates most of the steps and gets you up and running if you do not need a custom display resolution.

## Hardware

- Raspberry Pi Zero 2
- Power supply
- Cables
- PIR sensor or RCWL-0516 _(for movement detection to turn the monitor on/off)_
- Monitor
- SD card
- Mouse / keyboard for the initial setup

You know, stuff to build a smart mirror or a kiosk system :-)


## Kiosk Mode Setup

My main source was: https://blog.r0b.io/post/minimal-rpi-kiosk/
Some information about the Trixie changes comes from here: https://alessandroscola.com/en/computers/web-kiosk-with-raspberry-pi-and-debian-13-trixie


### OS
The latest Trixie Lite version now works, too. I have documented the changes in this guide and linked the source above.

The original approach I found starts with installing **Raspberry Pi OS (Legacy) Lite** from here: https://www.raspberrypi.com/software/operating-systems/ or with **Raspberry Pi Imager**.

### Set Up the OS
After you start the Pi for the first time and the installation is complete, open the Pi configuration tool:
```bash
sudo raspi-config
```

Enable SSH there:

1. (3) Interface Options
2. (I2) SSH
3. Yes and ENTER
4. Finish

Now configure the boot options for console autologin:

1. (1) System Options
2. (S5) Boot / Auto Login
3. (B2) Console Autologin
4. Yes and ENTER
5. Finish

For Trixie autologin:
1. (1) System Options
2. (S6) Auto Login
3. Yes and ENTER

### Additional Software Packages and Settings
Now you can continue locally or via SSH.

#### 1. Update the Package List
```bash
sudo apt-get update -qq
```

#### 2. Install the Packages
```bash
sudo apt-get install --no-install-recommends xserver-xorg-video-all \
  xserver-xorg-input-all xserver-xorg-core xinit x11-xserver-utils \
  chromium-browser unclutter
```

!!! New installations use `chromium` instead of `chromium-browser`.

#### 3. Create the .bash_profile
```bash
nano /home/pi/.bash_profile
```
Content:
```sh
if [ -z $DISPLAY ] && [ $(tty) = /dev/tty1 ]
then
  startx
fi
```
Save with `Ctrl + S` and close with `Ctrl + X`.
> This automatically starts the GUI. It checks the display and terminal first, so you do not accidentally start Chromium whenever you connect via SSH.

#### 4. Create the .xinitrc
```bash
nano /home/pi/.xinitrc
```
Content:
```sh
#!/usr/bin/env sh
xset -dpms
xset s off
xset s noblank

unclutter &
chromium-browser http://IP.TO.YOUR.HA:8123 \
  --window-size=1920,1080 \
  --window-position=0,0 \
  --start-fullscreen \
  --kiosk \
  --noerrdialogs \
  --disable-translate \
  --no-first-run \
  --fast \
  --fast-start \
  --disable-infobars \
  --disable-features=TranslateUI \
  --overscroll-history-navigation=0 \
  --disable-pinch \
  --accept-lang=de-DE
```
Save with `Ctrl + S` and close with `Ctrl + X`.
**<u>Important things:</u>**
1. If you later <u>rotate</u> your display or do not have a Full HD display, adjust the <u>window-size</u> accordingly.
2. <u>accept-lang=de-DE</u> should match the language you need in the kiosk system. Otherwise, JavaScript output such as dates will be displayed in English. Language codes can be found here: http://www.lingoes.net/en/translator/langcode.htm
3. In newer installations, `--overscroll-history-navigation=0` does not work. Add `OverscrollHistoryNavigation` to the `--disable-features` option, or start Chromium without kiosk and fullscreen mode, open `chrome://settings/`, go to Accessibility, and disable switching between pages.

#### 5. Graphics Settings
To get some "old" code running, we have to deactivate the "new" graphics driver. This may affect hardware support, but in my case everything works fine.

```bash
sudo nano /boot/config.txt
```

1. Comment out the following line with `#`:
```bash
dtoverlay=vc4-kms-v3d
```
On my Trixie system running on a Raspberry Pi 3, I had to add `dtoverlay=vc4-fkms-v3d` for the fake KMS driver. After that, it worked with the monitor on/off scripts below.

2. Add `gpu_mem=128`.
3. Add `display_hdmi_rotate=3` if you want to rotate your display.
1 = 90°, 2 = 180° and 3 = 270°
4. Save with `Ctrl + S` and close with `Ctrl + X`.

```bash
sudo reboot
```

## Turn the Monitor On/Off Based on Movement
If you want to power off your monitor with a script and turn it back on when movement is detected, follow the next steps.
The scripts are based on those from here: https://forum.magicmirror.builders/topic/6291/howto-turn-on-off-your-monitor-time-based-pir-button-app. I have added some time-based functionality.

### Hardware
You can use a simple PIR sensor or an RCWL-0516, for example. Both have the same wiring.
- 5V
- Ground
- Connect the output to the pin used in `monitor.py`, e.g. GPIO17 => pin 11 on the board.

### Required Files
The files you need are in the `monitor_on_off` directory. Copy them to your Pi user's home directory, which is `/home/pi/` by default. If you renamed the user, update the paths to the shell scripts in `monitor.py`.

Now make the files executable:
```bash
chmod +x monitor_on.sh
chmod +x monitor_off.sh
chmod +x monitor.py
```

### Autostart
```bash
sudo nano /etc/rc.local
```
Add the following line to the file (above `exit 0`):
```bash
python3 /home/pi/monitor.py &
```
Save with `Ctrl + S` and close with `Ctrl + X`.

```bash
sudo reboot
```

### X Server Crashes After Changing the Hostname
If you change your Pi's hostname with `raspi-config` _after_ installation, you have to update or add the `xauth` configuration for the X server.

Source: https://stackoverflow.com/questions/20611783/after-changing-hostname-gedit-and-other-x-clients-dont-open

```bash
xauth list
```

This shows the data you need. Copy the `/unix:0` entry and add it for the new hostname:

```bash
xauth add "$(hostname)/unix:0" MIT-MAGIC-COOKIE-1 bd988401cbf8xxxxxxxxxxxxxxxxxxxx
```

After `add`, you can insert the copied entry, but add quotes around the hostname/display field and replace the old hostname with your new one.

## Smart Mirror Dashboard Setup

### Basics

Now we have to create a nice dashboard to display in kiosk mode. I started with these basic steps:
1. Create a new user / person for the mirror.
2. Create a dashboard for the mirror.
3. Log in to the kiosk with that user and set the dashboard as the default.
4. Choose dark mode for themes.

The rest can be done in Home Assistant using another browser.

I have created a basic black-and-white theme based on the Google theme: https://github.com/JuanMTech/google-theme.
If you have not installed any themes yet, add the following to `configuration.yaml`:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

After that, upload `/themes/smart_mirror/smart_mirror.yaml` to the `/themes/` directory. Reload the YAML configuration in Home Assistant.

Now you can set this theme as the default for the new dashboard.

This could be the last step if you do not want to go deeper into the rabbit hole and prefer to use the cards you already have. If so, have fun :-) Otherwise, see you in the next step!
<br>
<br>

---

### Advanced Setup
For most of the following steps, you may need to install HACS: https://hacs.xyz/docs/setup/download/
<br><br><br>
<u>I have used the following HACS additions:</u>
<br>
1. Kiosk Mode: https://github.com/maykar/kiosk-mode. It hides the header bar and menu.

This is the configuration in my dashboard's raw configuration editor:
```yaml
kiosk_mode:
  non_admin_settings:
    hide_header: true
    hide_sidebar: true
```
<br>

2. For specific purposes, I have installed the following integrations and cards:

  **A Garbage Collection Schedule:** https://github.com/mampfes/hacs_waste_collection_schedule `with HACS`

  This provides a calendar with the configured garbage collection dates. You can use the calendar card in the seven-day list mode or the Home Feed Card from HACS: https://github.com/gadgetchnnel/lovelace-home-feed-card

  My configuration:
  ```yaml
  type: custom:home-feed-card
  calendars:
  - calendar.stadtreinigung_dresden
  calendar_days_forward: 7
  show_empty: false
  compact_mode: true
  show_icons: false
  ```

  ***

  **B Gas Station Prices:** https://www.home-assistant.io/integrations/tankerkoenig/ `official integration`

  This integration provides fuel prices for nearby gas stations. The `API Key` option is a little hard to find:
  1. Visit: https://creativecommons.tankerkoenig.de/
  2. Click on `API-KEY`
  3. Click on `API-KEY` again. The first click takes you to the terms.

  After that, you can configure the integration.

  Initially, I used a tile for each station, visible only when the station is open:
  ```yaml
  type: tile
  entity: sensor.STATION_STREET_ADRESS_super
  vertical: false
  visibility:
  - condition: state
    entity: binary_sensor.STATION_STREET_ADRESS_status
    state: 'on'
  name: 'MY STREET ADRESS'
  state_content:
  - state
  - fuel_type
  layout_options:
  grid_columns: 4
  grid_rows: 1
  ```

  For a better look, I created my own tile for the `Tankerkoenig` integration. You will find all the information you need in the other repository: https://github.com/freequenzart/Custom-Lovelance-Card-for-Tankerkoenig-integration


  ***

  **C Departure Times for Public Transport:** https://github.com/VDenisyuk/home-assistant-transport `manual installation`

  This integration is specific to certain locations. You may have to choose another one for your region. The basic integration works fine, but the linked Lovelace card only worked after some changes, so I built my own:

  You will find the code here: [custom_cards/dvb-card.js](custom_cards/dvb-card.js).

  > 1. Copy the card module to the `www` directory of your Home Assistant installation. If the directory does not exist, create it.

  > 2. Go to your Home Assistant dashboard, click "Edit dashboard" in the top-right corner, then choose "Manage resources" in the same corner.

  > 3. Add a new resource with the URL `/local/dvb-card.js` and select the JavaScript module type, then click "Create". Go back to your dashboard and refresh the page.

  > 4. Now you can add the custom card and integrate it with your sensor. Click "Add card -> Manual" or just go to "Raw configuration editor" and use this config.

  Example configuration:
  ```yaml
  type: custom:dvb-card
  max_entries: 8
  show_title: true
  entities:
  - sensor.YOUR_SELECTED_STREET
  ```

  Feel free to translate it into English or another language :-)

  For the integration config, please follow the linked guide.


  ***

  **D Auto Reload Card:** `with HACS`

  After using the new setup for a while, I noticed that some cards stopped updating. The solution was to add the Auto Reload Card, which can be found here: https://github.com/ben8p/lovelace-auto-reload-card.
  At the moment, I have set it to reload every 20 minutes, but I think it can be set to 60 minutes.

  ```yaml
  type: custom:auto-reload-card
  delay_in_min: 20
  ```

  ***

  **E onScreen Keyboard Card:** `with HACS`

  For a simple on-screen keyboard solution, I have created the [onScreen Keyboard Card](https://github.com/freequenzart/onscreen-keyboard-card). It is available in HACS and lets you add an on-screen keyboard to your Home Assistant dashboard.

<br>
<br>

---


<br>
<br>

3. I have created some template sensors and used them in Markdown cards:
`Settings` -> `Devices` -> `Helper` -> `Add` -> `Template` -> `Template for a Sensor`
<br>

---

#### Date and Time
Sensor for the date with weekday and month names (in German; in my code, I call it "Deutsches Datum" -> German date):
```python
{% set months = ["Januar", "Februar", "März", "April", "Mai", "Juni", "Juli", "August", "September", "Oktober", "November", "Dezember"] %}
{% set days = ["Montag", "Dienstag", "Mittwoch", "Donnerstag", "Freitag", "Samstag", "Sonntag"]  %}
{{ days[now().weekday()] }}, {{ now().day }}. {{ months[now().month-1] }} {{ now().year }}
```

Sensor for the time in 24-hour format (in my code, I call it "Uhrzeit 24h" -> time in 24-hour format):
```python
{{ now().strftime('%H:%M') }}
```

The Markdown for the card looks like this:
```yaml
type: markdown
entities:
  - sensor.uhrzeit_24h
  - sensor.deutsches_datum
content: |
  <center>
    <h1>{{ states(config.entities[0]) }}</h1>
    <h2>{{ states(config.entities[1]) }}</h2>
  </center>
```
<br>

---

#### Welcome Message Based on the Time of Day
You may know the time-based greetings from the good old Magic Mirror project. If you want something similar, you can start with this basic example:

Sensor for the text (in my code, I call it "Botschaft im Spiegel" -> message in the mirror):
```python
{% if now().hour < 6 %}
  {{ [
    "I hope you sleep well!",
    "Sweet dreams, the night is still young!",
    "Counting sheep already? Rest well!",
    "The stars are out — time to recharge."
  ] | random }}
{% elif now().hour < 11 %}
  {{ [
    "Good morning, good morning, good morning sunshine!",
    "Rise and shine, a new day awaits!",
    "Morning! Grab a coffee and conquer the day.",
    "Wakey wakey! The world is ready for you."
  ] | random }}
{% elif now().hour < 14 %}
  {{ [
    "Lunchtime. We're sure to be cooking delicious meals again soon!",
    "Time to refuel — what's on the menu today?",
    "Midday break! Treat yourself to something tasty.",
    "Hungry yet? Lunch is the highlight of the day."
  ] | random }}
{% elif now().hour < 18 %}
  {{ [
    "Beer o'clock is the best time at work!",
    "Afternoon slump? Push through, you've got this!",
    "The finish line is in sight — keep going!",
    "Almost there, the evening is calling."
  ] | random }}
{% elif now().hour < 21 %}
  {{ [
    "I'm looking forward to a delicious dinner!",
    "Evening vibes — time to unwind and relax.",
    "Dinner time! Enjoy every bite.",
    "Kick back, the hard part of the day is done."
  ] | random }}
{% else %}
  {{ [
    "You turn night into day! But sleep well soon.",
    "Burning the midnight oil? Don't forget to rest.",
    "The night owl strikes again! Take it easy.",
    "Still up? The pillow misses you."
  ] | random }}
{% endif %}
```
The Markdown for the card looks like this:
```yaml
type: markdown
entities:
  - sensor.botschaft_im_spiegel
content: |
  <center>
    <h2>{{ states(config.entities[0]) }}</h2>
  </center>
```
<br>

---

#### Headings
For a consistent look across headings, I simply turned off the titles in the cards and used Markdown cards like this:

```yaml
type: markdown
content: |-
  ## 
  ## My Markdown Heading
```
Alternatively, you can use the "new" heading cards.


## Summary
How you create the basic dashboard is up to you. You can use a grid or the new experimental areas, but I recommend using horizontal and vertical stacks.
