# First Capture

- **Archive:** `first-capture.zip` (`perimeter.pcap`)
- **Category:** `easy` · `pcap` · `http`
- **Flag:** `Matecc{vFnkFeZ8nD_4S333lWn8yUkt}`

## Decoys Ignored
- TCP stream `47652` includes `X-Analyst-Note` pointing to an HTML comment inside the `404 Not Found` response for `/flag.txt` (`Matecc{1T9_yjGQYD_qBN90_PDhevo5}`).

## Solution
1. Filter out 404/403/501 responses and default `It works!` pages from the Nikto scan traffic.
2. In TCP stream `47653` (`10.120.44.131:47653 -> 10.120.44.135:80`), the scanner requests `GET /~backup/handover-notes.txt` and receives `HTTP/1.1 200 OK` (`Content-Encoding: gzip`, `Transfer-Encoding: chunked`).
3. Dechunking and gzip-decompressing the response body yields:
   `- break-glass token for the kangaroo tracker: Matecc{vFnkFeZ8nD_4S333lWn8yUkt}`

## Kali Reproduction
```bash
unzip first-capture.zip
mkdir http_out && tshark -r perimeter.pcap --export-objects http,http_out
cat http_out/handover-notes.txt
```
