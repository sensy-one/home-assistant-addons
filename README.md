<a href="https://sensy-one.com"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/logo-dark.svg"><img alt="Sensy-One" src=".github/logo-light.svg" height="40"></picture></a>

# Zone Editor

[![Version](https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsensy-one%2Fhome-assistant-addons%2Fmain%2Fzone-editor%2Fconfig.yaml&query=%24.version&label=version&color=2EA44F&style=for-the-badge)](zone-editor/CHANGELOG.md) [![Home Assistant](https://img.shields.io/badge/Home%20Assistant-add--on%20%7C%20Docker-18BCF2?style=for-the-badge&logo=homeassistant&logoColor=white)](#get-started) [![Discord](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv9%2Finvites%2FTB78Wprn66%3Fwith_counts%3Dtrue&query=%24.approximate_member_count&suffix=%20members&label=Discord&logo=discord&logoColor=white&color=5865F2&style=for-the-badge)](https://discord.com/invite/TB78Wprn66)

## Welcome

The Zone Editor lets you draw detection zones on a floorplan of your room and watch live targets and a heatmap of where people move. Zones are saved to the sensor itself, so they keep working when the Zone Editor is closed. It runs as a Home Assistant add-on, or as a Docker container next to Home Assistant, and works with the [S1 Basic](https://sensy-one.com/products/s1-basic), [S1 Pro (WiFi)](https://sensy-one.com/products/s1-pro-multi-sense-1), [S1 Pro (Zigbee)](https://sensy-one.com/products/s1-pro-multi-sense-zigbee), [E1 Pro (PoE-WiFi)](https://sensy-one.com/products/e1-pro-multi-sense), [S1](https://github.com/sensy-one/S1) and [E1](https://github.com/sensy-one/E1).

This repository holds the add-on and the setup guide.

## Get started

### What you need

- A Sensy-One presence sensor that is already added to Home Assistant (setup guides: [S1 Basic](https://github.com/sensy-one/S1-Basic), [S1 Pro (WiFi)](https://github.com/sensy-one/S1-Pro-Multi-Sense), [S1 Pro (Zigbee)](https://github.com/sensy-one/S1-Pro-Multi-Sense-Zigbee), [E1 Pro (PoE-WiFi)](https://github.com/sensy-one/E1-Pro-Multi-Sense), [S1](https://github.com/sensy-one/S1), [E1](https://github.com/sensy-one/E1)).
- Home Assistant OS or a Supervised install for the app (add-on), or any Home Assistant install plus a machine running Docker.
- At least one floor in Home Assistant. Create floors under **Settings > Areas, labels & zones**. The Zone Editor builds one floorplan per floor.
- A computer with a mouse to draw the floorplan and zones. On phones and tablets the floorplan is view-only.

### 1. Install the Zone Editor

1. Open [Add the Sensy-One add-on repository to Home Assistant](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsensy-one%2Fhome-assistant-addons) and confirm, or add it by hand:
   1. In Home Assistant, go to **Settings > Apps > App store** (**Settings > Add-ons > Add-on Store** in older Home Assistant versions).
   2. Open the menu (three dots, top right), select **Repositories**, add `https://github.com/sensy-one/home-assistant-addons` and close the dialog.
2. Find **S1 Zone editor** in the **Sensy One Add-ons** section of the store. This is the Zone Editor. If it is not listed, reload the page or open the menu and select **Check for updates**.
3. Select **Install** and wait until the installation finishes.
4. Select **Start** and turn on **Show in sidebar**.

The add-on has no options. It connects to Home Assistant through the Supervisor, so you do not need an access token, and it is only reachable behind your Home Assistant login.

<details>
<summary>Optional: Run the Zone Editor in Docker</summary>

If your Home Assistant runs without add-ons, for example Home Assistant Container, run the Zone Editor as a Docker container instead. These installs have no Supervisor, which the add-on needs.

1. In Home Assistant, open your profile, go to **Security** and create a **long-lived access token**. Copy it.
2. On the Docker host, create a folder with a file named `docker-compose.yaml` with this content:

   ```yaml
   services:
     zone-editor:
       image: ghcr.io/sensy-one/zone-editor:latest
       container_name: sensy-zone-editor
       environment:
         - HA_URL=http://${HOME_ASSISTANT_IP:-homeassistant.local}:8123
         - HA_TOKEN=${LONG_LIVED_ACCESS_TOKEN?error}
       ports:
         - 8099:8099
       volumes:
         - ./data:/data
   ```

   The `volumes` lines keep your floorplans when the container is recreated. The example file in [zone-editor/docker-compose.yaml](zone-editor/docker-compose.yaml) does not have them, so add them if you start from that file. Your zones are stored on the sensors, so they are never lost with the container.

3. In the same folder, create a file named `.env` with the IP address of your Home Assistant and the token from item 1:

   ```env
   HOME_ASSISTANT_IP=your_home_assistant_ip_here
   LONG_LIVED_ACCESS_TOKEN=your_long_lived_access_token_here
   ```

   If your Home Assistant uses HTTPS or a port other than 8123, change the `HA_URL` line in `docker-compose.yaml` to match.

4. Start the container:

   ```bash
   docker compose up -d
   ```

5. Open `http://<docker-host-ip>:8099` in your browser. In Docker, port 8099 has no login of its own and uses your long-lived token for every request. Keep it on your local network, never forward it to the internet, and keep the `.env` file private.

</details>

### 2. Open it and select your sensor

1. Open the Zone Editor:
   - Add-on: select **S1 Zone editor** in the Home Assistant sidebar.
   - Docker: open `http://<docker-host-ip>:8099` in your browser.
2. Open the **Device** list. Your Sensy-One presence sensors are listed automatically.
3. Select a sensor. **Live Targets** shows its field of view, its zones and the people it detects right now.

A sensor appears in the list when its manufacturer in Home Assistant is Sensy-One and it has target X and Y entities. Keep those entities enabled, or no live targets show. Keep the default entity IDs, because the Zone Editor finds the target, zone and range entities by their names.

On an E1 Pro, set **RADAR | Installation Method** in Home Assistant to **Side** for a wall or **Top** for a ceiling before you draw zones. The Zone Editor follows this setting.

### 3. Build the floorplan

1. Select **Floorplan** (top left), select a floor in the **Floor** list and switch to **2D**. The drawing tools show only in 2D on a computer.
2. The tools are icons in the toolbar at the bottom right; hover over an icon to see its name. Select the **Walls** tool (two dots joined by a line).
3. Click to place wall points. To draw a segment of an exact length, type the length in centimetres and press **Enter**. Right-click to end a wall and start a new one, for example for interior walls.
4. Select the **Sensors** tool, select your sensor in the list and click where it is mounted. Drag it to move it, and use the field-of-view handles to turn it until it faces the same way as the real sensor.
5. Select **Save** to store the floorplan.

Undo with **Ctrl+Z** (**Cmd+Z** on macOS), redo with **Ctrl+Shift+Z** or **Ctrl+Y**, and press **Esc** to cancel the active tool. Edit in 2D; in 3D, dragging rotates the view.

In Floorplan view, **Clear** removes the whole floorplan of that floor: walls, placed sensors and air markers. Zones already saved on the sensors stay.

### 4. Draw your zones

Each sensor has three detection zones and one exclusion zone.

1. Select the sensor, then select **Zone 1**, **Zone 2**, **Zone 3** or **Exclusion Zone**. In Floorplan view, use the **Zone polygon** tool.
2. Click to add points, up to eight per zone. Drag a point to move it, click an edge to add a point, and right-click a point to remove it. A zone needs at least three points to work.
3. Select **Save**. All four zones are written to the sensor, so they keep working after a restart and when the Zone Editor is closed. In Floorplan view, **Save** also stores the floorplan and saves the zones of every placed sensor.
4. Walk through the room and check the result in **Live Targets**. Your zones are active.

To remove a zone, leave Floorplan view, select the sensor and the zone, select **Clear**, then **Save**.

### Optional steps

<details>
<summary>Optional: Place an air quality marker</summary>

1. Select the **Air quality** tool and click to place a marker that shows the live air readings of a sensor.
2. Select **Save** to store the floorplan.

</details>

<details>
<summary>Optional: Limit the detection range</summary>

To limit how far the sensor looks, type a value in **Detection range** (0 to 600 cm) and select the **Save** button next to it, or press **Enter**.

</details>

<details>
<summary>Optional: Show the heatmap</summary>

Select **Heatmap** to see where people have been over the last 1 to 24 hours. It uses the target history in the Home Assistant recorder, so it fills over time.

</details>

## Firmware updates

The Zone Editor is software, so you update the add-on or the Docker image. Your sensor firmware is updated from your sensor's own repository. See the [changelog](zone-editor/CHANGELOG.md) for what changed in each version. In Docker, use **Optional: Update the Docker container** under [Other ways to update](#other-ways-to-update).

### Update in Home Assistant

1. When a new version is available, Home Assistant shows it under **Settings > Updates**. You can also go to **Settings > Apps** (**Settings > Add-ons** in older versions) and select **S1 Zone editor**.
2. Select **Update** and wait until the add-on has restarted.

Your floorplans are kept in the add-on's data folder and your zones on the sensors, so both stay after an update.

### Other ways to update

<details>
<summary>Optional: Update the Docker container</summary>

1. Open a terminal in the folder with `docker-compose.yaml`.
2. Pull the latest image and recreate the container:

   ```bash
   docker compose pull && docker compose up -d
   ```

Your floorplans stay only when `./data:/data` is set under `volumes`, see **Optional: Run the Zone Editor in Docker** in [step 1](#1-install-the-zone-editor).

</details>

---

Questions or ideas? Join the community on Discord or open an [issue](../../issues).

[![Join our Discord](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv9%2Finvites%2FTB78Wprn66%3Fwith_counts%3Dtrue&query=%24.approximate_member_count&suffix=%20members&label=Join%20our%20Discord&logo=discord&logoColor=white&color=5865F2&style=for-the-badge)](https://discord.com/invite/TB78Wprn66)

[sensy-one.com](https://sensy-one.com) · [Licence](LICENSE)
