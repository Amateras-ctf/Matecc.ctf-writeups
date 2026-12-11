# Sticker Key

- **Archive:** `sticker-key.zip` (`lab-air.pcap`)
- **Category:** `hard` · `pcap` · `wifi` · `wpa2` · `802.11`
- **Flag:** `Matecc{KhWimFzkexeZksByJyNrITrn}`

## Decoys Ignored
- Unencrypted HTTP response on `KD-Guest` (`pkt 33`, `/portal/quickstart.html`) displays voucher `Matecc{IBgWJ55S6PTlZBjqwZrAnZjb}` with an HTML comment claiming it is the flag.

## Solution
1. `/portal/quickstart.html` states the factory Wi-Fi key rule: unit serial number without dashes + last 4 lowercase hex digits of the radio MAC address.
2. From `KD-Lab-7A31` Probe Response (`pkt 13`), WPS serial is `KR2-2611-04473` and BSSID is `0a:91:b1:2c:7a:31` -> WPA2-PSK = `KR22611044737a31`.
3. Derive PMK (`PBKDF2-HMAC-SHA1`) and PTK from the 4-way handshake (`pkts 92, 94, 96, 98`), decrypt the AES-CCMP HTTP download (`pkt 114`), and zlib-decompress `kd-r2.cfg.z` to extract `admin.recovery_token=Matecc{KhWimFzkexeZksByJyNrITrn}`.
