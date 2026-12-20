# FritzBox-Mesh-Analysis

Analysis of a FRITZ!Mesh network (FRITZ!Box plus FRITZ!Repeater) based on the devices' email notifications.

## Input

`input/` contains `.eml` files:

- Daily "Nutzungs- und Verbindungsdaten" reports of the FRITZ!Box and FRITZ!Repeater.
- WLAN guest access login and logout notifications.

## Analysis

`Mesh Analysis.ipynb` parses all `.eml` files in `input/`:

1. Decodes the quoted-printable email payloads.
2. Extracts the event table (columns "Datum" and "Ereignis") from the HTML body.
3. Combines all events into one DataFrame sorted by timestamp.
4. Keeps the device login and logout events and extracts operation, device name, IP address, and MAC address.
5. Aggregates per MAC address: observed device names, observed IP addresses, and number of connections.

## Requirements

- Python 3
- `pandas`
- `beautifulsoup4`
