# openhab-export-to-wunderground

Interactive Bash script that pushes OpenHAB sensor states to a [Weather Underground](https://www.wunderground.com/) personal weather station (PWS) using the OpenHAB REST API, `curl`, and `cut`.

## What it does

1. Runs a short setup wizard: your Weather Underground station ID and password, the OpenHAB server's IP/port, and up to **2** OpenHAB item names to export (defaults: a temperature item and a humidity item).
2. Fetches each item's current state from `http://<openhab>:<port>/rest/items/<item>/state`.
3. Uploads the readings to Weather Underground's `updateweatherstation.php` endpoint (`action=updateraw`).
4. Optionally generates `habwundercron.sh` — the same upload with your settings baked in — ready to drop into cron.

## Requirements

- Bash, `curl`, `cut`
- An OpenHAB server with its REST API reachable from the machine running the script
- A Weather Underground PWS account (station ID + station password)

## Usage

```bash
chmod u+x habwunder.sh
./habwunder.sh
```

Answer the prompts. The script performs one live upload, then asks whether to write the cron script. If yes, schedule it — e.g. every 15 minutes:

```
*/15 * * * * /home/<username>/habwundercron.sh
```

## Notes

- Values are truncated to their first 5 characters (`cut -c 1-5`) — fine for temperature/humidity, but widen the cut if you export fields with longer values.
- The generated cron script stores your Weather Underground password in plain text; keep it readable only by your user (`chmod 600`).
- To export more than two values, add fields to the `curl --data` string in both `habwunder.sh` and the cron template at the end of the script.