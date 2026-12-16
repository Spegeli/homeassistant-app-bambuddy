# BamBuddy (Daily) - Documentation

## Sidebar (Home Assistant Ingress)

BamBuddy opens in the Home Assistant sidebar (turn on **Show in sidebar** on the app's **Info** tab) and with **Open Web UI**. That works wherever Home Assistant does: on the LAN, over HTTPS, through Home Assistant Cloud and in the Companion app. No port has to be opened and nothing is embedded; Home Assistant handles the login, and only Home Assistant administrators see the panel. If BamBuddy's own authentication is on, it asks for its login in the panel as well.

How it works: the app rebuilds BamBuddy's frontend from the same release with a small set of changes (`ingress/` in this repository) so it runs below Home Assistant's Ingress path, and nginx inside the app serves Ingress to the Supervisor only. Opened directly on port 8000, BamBuddy is unchanged.

Not available through Ingress (use port 8000 on the LAN for these):

- the virtual printer, which slicers reach on the printer ports
- **Open in slicer** links: the slicer has no Home Assistant session
- installing BamBuddy as an app (PWA) and its offline cache

---

## Configuration Options

### Trusted Frame Origins

A list of URLs that are allowed to embed BamBuddy in an iframe. Required when using a **Webpage Card** or **Webpage Panel** inside the Home Assistant dashboard.

| Option | Type | Default |
|--------|------|---------|
| `trusted_frame_origins` | `list of str` | `["http://homeassistant.local:8123"]` |

**Format:** Each entry must be a full origin - protocol, hostname, and port (if non-standard). Do not include a trailing slash or path.

**Examples:**
```
http://homeassistant.local:8123
http://192.168.178.3:8123
https://my-ha-instance.example.com
```

Add every origin from which you access Home Assistant. If you access HA from multiple addresses (local IP, local hostname, external domain), add all of them.

> **Note:** iFrame embedding via an HTTPS origin into an HTTP BamBuddy instance (port 8000) will be blocked by the browser due to mixed content policy. This approach works reliably on LAN with HTTP only.

> **Not needed for the sidebar:** Ingress serves BamBuddy on Home Assistant's own origin, whatever this list contains.

---

### Network Storage (External Folders)

BamBuddy's File Manager supports linking external folders (e.g. a NAS or USB drive) as external roots. In Home Assistant, this is done by adding network storage via HA and then enabling the corresponding mount in the add-on configuration.

| Option | Type | Default |
|--------|------|---------|
| `enable_share` | `bool` | `false` |
| `enable_media` | `bool` | `false` |

**When to use which:**
- **Share** (`enable_share`): For network storage added as **"Freigabe"** (Share) type in HA - accessible at `/share/[name]` in BamBuddy
- **Media** (`enable_media`): For network storage added as **"Medien"** (Media) type in HA - accessible at `/media/[name]` in BamBuddy

**Step-by-step setup:**

**1. Add network storage in Home Assistant**

Go to **Settings -> System -> Storage -> Add Network Storage**, enter your server (IP or hostname), share name, and choose the type:
- **Freigabe** -> use `enable_share`
- **Medien** -> use `enable_media`

**2. Enable the mount in BamBuddy**

In the add-on configuration, enable **Enable Share Storage** and/or **Enable Media Storage** depending on what you added in step 1. Save and restart the add-on.

**3. Link the folder in BamBuddy**

In BamBuddy, go to **File Manager -> Link External Folder** and enter the path:
- For Share storage: `/share/[your-storage-name]`
- For Media storage: `/media/[your-storage-name]`

> **Read-only:** The mount provides read/write access by default. To prevent BamBuddy from modifying files on the network storage, enable **Nur Lesen** (Read Only) in the "Link External Folder" dialog inside BamBuddy.

> **Note:** The toggles only control whether BamBuddy can see the storage - the actual network share must be set up and connected in HA first.

---

### Self-Signed CA Certificate

If BamBuddy has to reach an HTTPS service that uses a self-signed certificate or one signed by a private CA (for example a self-hosted Spoolman, a notification endpoint or your Home Assistant instance), it denies the connection by default. This option lets you provide your own CA certificate so that BamBuddy can trust it.

| Option | Type | Default |
|--------|------|---------|
| `use_system_trust_store` | `bool` | `false` |
| `certfile` | `str` | `custom_ca.crt` |

**Steps:**

1. Export your CA certificate in PEM format - the public CA certificate only, no private key. The file name may end in `.crt` or `.pem`.
2. Open the **File Editor** in Home Assistant and navigate to:
   `addon_configs` -> `[slug]_bambuddy_daily`
3. Upload or create the certificate file there (e.g., `custom_ca.crt`). A subfolder works too (e.g., `certs/my_ca.pem`).
4. In the add-on configuration, enable **Use System Trust Store** and set **CA Certificate Filename** to the filename you used in step 3.
5. Restart the add-on.

> **Note:** Only the CA certificate (public part) is required - not `fullchain.pem` and not a private key file.

> **Note:** If the certificate file is not found at startup or is not a PEM certificate, BamBuddy will log a warning and start anyway - without the custom CA. Check the add-on log if HTTPS connections to your HA instance fail.

---

### Debug Mode

Enables verbose debug logging for BamBuddy. Useful when troubleshooting issues or reporting bugs.

| Option | Type | Default |
|--------|------|---------|
| `debug` | `bool` | `false` |

**When to enable:** Only enable debug mode when actively diagnosing a problem. Debug logging can produce a large amount of output and may impact performance.

---

## Virtual Printer

BamBuddy supports a Virtual Printer feature that emulates a Bambu Lab printer on your network, allowing slicers to send print jobs directly to BamBuddy.

When a Virtual Printer is created and started in BamBuddy, it will bind to the following ports on your Home Assistant host:

| Port(s) | Protocol | Purpose |
|---------|----------|---------|
| 3000, 3002 | TCP | Slicer handshake / bind detection |
| 2021 | UDP | SSDP printer discovery (LAN only) |
| 8883 | TCP | MQTT (TLS) |
| 990 | TCP | FTPS file transfer control |
| 6000 | TCP | File transfer tunnel (TLS) / Chamber Image camera (P1 / A1 / A2) |
| 322 | TCP | RTSP camera (X1 / X2 / H2 / P2) |
| 2024-2026 | TCP | Proprietary slicer ports (A1 / P1S) |
| 50000-50029 | TCP | FTP passive data transfers |

> **Warning - Potential conflicts:** These ports are only bound when a Virtual Printer is active in BamBuddy. If another Home Assistant App or service already occupies one of these ports, the Virtual Printer will fail to start. The most common conflict is **port 8883** with the **Mosquitto MQTT Broker** Add-on. Check your running services before enabling a Virtual Printer.

### Certificate Installation (Required for Slicer Connection)

To allow your slicer (Bambu Studio / OrcaSlicer) to trust the Virtual Printer's TLS certificate, you must add BamBuddy's CA certificate to the slicer once.

**1. Get the certificate**

**Easiest:** In BamBuddy, open **Settings -> Virtual Printer -> Slicer certificate** and download the script for your system. It adds the certificate to Bambu Studio and OrcaSlicer for you:

- **Windows:** double-click the `.cmd` file and confirm the prompt. It adds the certificate again after every slicer update.
- **Linux / macOS:** run the `.sh` file with `bash`, and again after a slicer update.

Then continue with step 3. Users without Settings access find the certificate on the **Connect slicer** page.

**Manually:** Copy the certificate from the same card, or open the **File Editor** at `addon_configs` -> `[slug]_bambuddy_daily` -> `data` -> `virtual_printer` -> `certs` -> `bbl_ca.crt`, and add it to the slicer as described in step 2. Copy the entire certificate (from `-----BEGIN CERTIFICATE-----` to `-----END CERTIFICATE-----`).

**2. Add the certificate to your slicer**

| Platform | Path |
|----------|------|
| Windows | `C:\Program Files\Bambu Studio\resources\cert\printer.cer` |
| macOS | `/Applications/BambuStudio.app/Contents/Resources/cert/printer.cer` |

Open the file in a text editor and **append** the copied certificate contents at the very end - after the last `-----END CERTIFICATE-----`. Do not replace existing content.

**3. Fully restart the slicer**

Close the slicer completely and reopen it. The Virtual Printer connection should now succeed.

---

## Data Persistence

All data (print archive, settings, logs) is stored persistently in the app's configuration folder (`addon_configs` -> `[slug]_bambuddy_daily`), which is accessible via the **File Editor** in Home Assistant. Your data is safe across updates and restarts.

**Uninstalling:** Home Assistant warns that the app's *private data folder* will be permanently deleted. BamBuddy stores its own data (database, print archive, logs) in the configuration folder instead, so this warning does not affect it. What decides is the switch **"Also delete the app's configuration folder (if used)"**:

- **Off** (default): your BamBuddy data stays and is used again after a reinstall.
- **On**: all BamBuddy data is permanently deleted.

The app options from the **Configuration** tab are reset to their defaults on uninstall.

---

## Crashes and the Watchdog

If BamBuddy crashes or is killed, for example by the system when memory runs out, the app stops and the log says why (e.g. `BamBuddy was killed by signal 9, halting app`). It does not restart itself inside the container.

To have Home Assistant restart it automatically, turn on **Watchdog** on the app's **Info** tab. The watchdog also restarts BamBuddy when its health check stops answering, and it gives up after repeated failed restarts instead of looping forever.

---

## Home Assistant Integration

The app runs BamBuddy; the [BamBuddy integration](https://github.com/Spegeli/hacs_bambuddy) (HACS) brings your printers into Home Assistant: entities for status, AMS, camera and controls, plus a dashboard card. When you set it up, enter the address you open BamBuddy with, e.g. `http://homeassistant.local:8000` (not `localhost`), and an API key created in BamBuddy.

---

## Support

For issues related to the **Home Assistant App packaging**, open an issue at:
https://github.com/Spegeli/homeassistant-app-bambuddy

For issues related to **BamBuddy itself**, please refer to the upstream project:
https://github.com/maziggy/bambuddy
