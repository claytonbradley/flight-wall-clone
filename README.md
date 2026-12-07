# FlightWall Raspberry Pi appliance

FlightWall is a local aircraft-traffic display driven by an existing PiAware/dump1090-fa receiver. The production Raspberry Pi runs the Python backend, serves the web interface, and displays it locally in Chromium kiosk mode. The display Pi does not have an SDR; it reads aircraft data from the separate receiver on the LAN.

## Production deployment

Production state verified December 7, 2026:

| Component | Current state |
| --- | --- |
| Display host | Raspberry Pi `raspberrypi`, `192.168.1.80`, ARMv7 |
| Operating system | Raspbian GNU/Linux 12 (Bookworm) |
| SSH and desktop account | `pi` |
| ADS-B receiver | `192.168.1.81` |
| Receiver feed | `http://192.168.1.81/skyaware/data/aircraft.json` |
| Display | 1824×984 TV connected directly to the Pi |
| Web interface | `http://192.168.1.80:8765` on the trusted LAN |
| Installed application | `/opt/flightwall` |
| Local configuration | `/opt/flightwall/config.json` |
| Kiosk startup | `/home/pi/.config/openbox/autostart` |
| Authoritative source | Windows checkout and GitHub `main` |

The retired Dell/T630 at `flightwall.local` / `192.168.1.151` is not part of the production installation. Do not use its services, files, or Git state to validate the wall.

The Pi is not a single-purpose host. It also runs unrelated web, database, home-automation, file-sharing, and monitoring services. FlightWall maintenance must not disable or remove those services.

### Important checkout status

The production files are installed under `/opt/flightwall` and the relevant system locations. As of December 7, 2026, the installed runtime files match commit `363b3ea`. Documentation-only commits can advance GitHub `main` without requiring a Pi deployment.

The checkout at `/home/pi/flight-wall-clone` is a legacy, dirty checkout at commit `b822734`. Its remote-tracking reference is also stale. It contains modified and untracked files and is not the authoritative deployment source. Do not run `git pull`, `git reset`, or the full installer from that checkout until its changes have been reviewed and reconciled. Production updates currently use tested, targeted file installation from the Windows checkout.

The `pi` account still reports that its default password has not been changed. Change it locally with `passwd`; do not record the replacement password in this repository.

## Current configuration

The production configuration currently uses:

- `listen_host`: `0.0.0.0`
- `listen_port`: `8765`
- `poll_seconds`: `5`
- `max_aircraft`: `5`
- `max_distance_miles`: unrestricted

`config.json` is installation-specific and must not be replaced by `config.example.json` during an update. The backend never changes the PiAware receiver.

## Runtime services

The following units are enabled and active in production:

- `flightwall.service`: Python backend and HTTP server.
- `lightdm.service`: local graphical login and Openbox kiosk session.
- `flightwall-hide-cursor@pi.service`: persistent XFixes cursor suppression.
- `flightwall-resource-monitor.timer`: five-minute memory-growth sampling.
- `flightwall-availability-monitor.timer`: one-minute HTTP and network recovery checks.
- `faa-registry-update.timer`: nightly FAA aircraft-index refresh.
- `NetworkManager.service`: network connectivity.

Systemd feeds the Pi hardware watchdog every 30 seconds. A true operating-system stall therefore causes a hardware reset. The reboot watchdog is five minutes.

### Availability recovery

Availability recovery is separate from memory monitoring:

- Two consecutive local HTTP failures restart `flightwall.service`.
- Three consecutive gateway failures restart the active network manager.
- Six continued gateway failures reboot the Pi.
- State is stored in `/var/cache/flightwall-monitor/availability-monitor.json`.

Inspect it with:

```sh
systemctl list-timers flightwall-availability-monitor.timer
sudo journalctl -u flightwall-availability-monitor.service --no-pager
```

### Resource monitoring

Every five minutes the resource monitor records available memory, swap use, Chromium proportional-set size, and backend proportional-set size. After at least six samples, it restarts only LightDM or the backend when that component exceeds both its absolute and sustained-growth thresholds. The resource monitor itself never reboots the Pi.

Samples are stored in `/var/cache/flightwall-monitor/resource-monitor.samples`. Thresholds can be overridden in the optional root-owned `/etc/default/flightwall-resource-monitor` file using the environment-variable names defined at the top of `resource-monitor.sh`.

```sh
systemctl list-timers flightwall-resource-monitor.timer
sudo journalctl -u flightwall-resource-monitor.service --no-pager
```

### SD-card write protection

The kiosk exports `TMPDIR=/dev/shm` before starting Chromium. Raspbian adds `--disable-dev-shm-usage` on this Pi, and setting `TMPDIR` keeps Chromium shared-memory traffic in RAM instead of continuously writing it to SD-backed `/tmp`.

Successful HTTP requests are omitted from the backend log; errors remain logged. Journald is configured with:

- `SystemMaxUse=256M`
- `SystemKeepFree=1G`
- `MaxRetentionSec=14day`

The configuration is installed at `/etc/systemd/journald.conf.d/flightwall.conf`.

### FAA aircraft index

`faa-registry-update.timer` checks every night at 1:00 AM local time. It downloads the FAA releasable-aircraft archive only when the local index is older than the latest expected FAA refresh. Only Mode-S hex, registration, manufacturer, and model are retained.

- Index: `/var/cache/flightwall/faa-aircraft.json`
- Metadata: `/var/cache/flightwall/faa-aircraft.meta.json`
- Owner: `flightwall:flightwall`

The root-run monitors use the separate `/var/cache/flightwall-monitor` directory so they cannot take ownership of the application cache and block FAA updates.

```sh
systemctl list-timers faa-registry-update.timer
cat /var/cache/flightwall/faa-aircraft.meta.json
sudo journalctl -u faa-registry-update.service --no-pager
```

## Production maintenance

Connect from another machine on the trusted LAN:

```sh
ssh pi@192.168.1.80
```

Basic health checks:

```sh
uptime
free -h
df -h /
vcgencmd measure_temp
vcgencmd get_throttled
systemctl --failed --no-pager
systemctl show -p RuntimeWatchdogUSec -p RebootWatchdogUSec
curl --max-time 5 http://127.0.0.1:8765/
curl --max-time 8 http://127.0.0.1:8765/api/aircraft
```

Service checks:

```sh
systemctl is-active \
  flightwall.service \
  lightdm.service \
  flightwall-hide-cursor@pi.service \
  flightwall-resource-monitor.timer \
  flightwall-availability-monitor.timer \
  faa-registry-update.timer \
  NetworkManager.service
```

Relevant logs:

```sh
sudo journalctl -u flightwall.service -n 100 --no-pager
sudo journalctl -u lightdm.service -n 100 --no-pager
sudo journalctl -u flightwall-hide-cursor@pi.service -n 100 --no-pager
sudo journalctl -p warning..alert --since "24 hours ago" --no-pager
```

Before deploying a change:

1. Make and test the change in the Windows checkout.
2. Run the full unit suite.
3. Commit and push GitHub `main`.
4. Install only the reviewed files needed by the Pi, preserving `/opt/flightwall/config.json` and unrelated services.
5. Restart only the affected FlightWall service.
6. Verify the local page, API, kiosk, timers, and external LAN access.
7. Confirm the installed files byte-match the committed source.

Do not reboot as a routine first response. Capture logs and service state before restarting anything unless the Pi is unreachable.

## Application behavior

The UI reports receiver connection state. Without a known receiver location, it lists the freshest aircraft first and leaves distance blank. If `receiver_lat` and `receiver_lon` are set, it sorts by distance. To restrict the display to a radius, set `max_distance_miles`; aircraft without a fresh position cannot pass a radius filter.

After three fresh position samples spanning at least six seconds, the distance column indicates radial motion relative to the receiver: `APPROACHING`, `MOVING AWAY`, or `CROSSING`. A rolling 30-second trend and hysteresis reduce label flicker. These labels describe movement relative to the receiver, not an airport arrival or departure.

Private U.S. aircraft prefer their registration as the primary identity when no verified airline or operator is known. A transmitted flight identifier can appear as secondary information. Verified airline/operator callsigns remain primary for commercial traffic.

### Aircraft enrichment

When enabled, ADSBDB supplies aircraft details and routes. Callsign route matches can be missing or inaccurate; the UI displays `-` when no route is known. Internet outages do not interrupt the local receiver display.

Aircraft descriptions prefer ADSBDB manufacturer/model data. When enrichment is incomplete, the backend checks SkyAware's static aircraft database on the receiver, HexDB, the rate-limited adsb.fi live-aircraft API, and finally the local FAA index for U.S. registrations. PiAware's live ICAO aircraft type remains available when make/model enrichment is unavailable.

`use_adsb_fi_supplement` optionally merges fresh aircraft positions from the personal, non-commercial adsb.fi open-data service. Enabling it sends the configured receiver coordinates to adsb.fi. Local PiAware identity and fresh positions take priority. Supplemental responses and positions older than 15 seconds are discarded.

### Airline logos

The project includes vetted standalone SVG symbols for several common carriers; see `static/logos/README.md` for the inventory, exclusions, sources, and trademark notice. Symbols use the airline ICAO code returned by ADSBDB, such as `DAL.svg` or `AAL.svg`.

When ADSBDB identifies an airline without a bundled asset and `auto_download_logos` is enabled, the backend searches Wikimedia Commons and prefers a standalone symbol. Downloads are limited to 1 MB and validated as PNG. The production logo cache is `/var/cache/flightwall/logos`.

To add a bundled carrier, place a trusted SVG in `static/logos`, name it with the uppercase ICAO code, and add that code to `BUNDLED_AIRLINE_LOGOS` in `app.py`. Do not place untrusted SVGs in this directory.

## Development

For a local development run:

1. Copy `config.example.json` to `config.json`.
2. Set `receiver_url` to a working PiAware aircraft JSON URL.
3. Run `python3 app.py`.
4. Open `http://127.0.0.1:8765`.

Run the offline standard-library unit tests with:

```sh
python3 -m unittest discover -s tests -v
```

The tests use mocked network responses, synthetic FAA archives, and temporary cache directories. They do not contact PiAware, ADSBDB, adsb.fi, FAA, or Wikimedia and do not modify production caches.

## Fresh installation

The repository contains `deploy.sh` and `flightwall-initial-deploy.sh` for a fresh Debian-compatible graphical host. This is not the current production Pi maintenance workflow.

Prepare a valid local `config.json`, then run:

```sh
sudo bash deploy.sh --kiosk-user YOUR_DESKTOP_USERNAME
```

The installer creates the `flightwall` service account, installs the backend and recovery services, configures LightDM/Openbox autologin, installs persistent cursor suppression, enables the FAA and monitoring timers, configures journal retention, runs the tests, and verifies the page and API. Use `--skip-packages` only for subsequent deployments after all required packages are installed.

For a new host that also needs Wi-Fi and repository setup:

```sh
sudo bash flightwall-initial-deploy.sh \
  --wifi-ssid YOUR_SSID \
  --wifi-password YOUR_WIFI_PASSWORD
```

Never commit Wi-Fi credentials or a personalized production `config.json`.

## Source references

- [dump1090-fa JSON format](https://github.com/edgeofspace/dump1090-fa/blob/master/README-json.md)
- [ADSBDB API response documentation](https://github.com/mrjackwills/adsbdb#readme)
- [FAA Releasable Aircraft Database](https://www.faa.gov/licenses_certificates/aircraft_certification/aircraft_registry/releasable_aircraft_download)
