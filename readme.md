# ⏱️ ez-iperf3 🚀

An user-friendly bash script that simplifies network performance testing with `iperf3`.

## Overview

`ez-iperf3` is a wrapper around the powerful `iperf3` command-line tool that automatically runs a sequence of network performance tests and provides a clear summary of results. Instead of running multiple commands manually, this script executes all common network tests in sequence and presents the results in an easy-to-read format.

## Features

- **Multiple Tests in One Command**: Run ping, upload, download, jitter, and packet loss tests with a single execution
- **Simple Interface**: Just specify the server IP (or use the default)
- **Pre-Test Validation**: Verifies server connectivity before running tests
- **Clear Summary**: Provides an organized summary of all test results
- **Visual Separators**: Uses terminal width to create clean visual separation between test sections

## Requirements

- `iperf3` command-line tool
  - On Arch Linux: `sudo pacman -S iperf3`
  - On Ubuntu/Debian: `sudo apt install iperf3`
  - On Fedora: `sudo dnf install iperf3`
  - On macOS: `brew install iperf3`
- A server with `iperf3` running in server mode (`iperf3 -s`)

## Usage

1. Make sure you have a server running `iperf3 -s` somewhere on your network
2. Make the script executable:
   ```bash
   chmod +x ez-iperf3
   ```
3. Run the script:
   ```
   ./ez-iperf3
   ```
4. Enter the IP address of your iperf3 server when prompted (or press Enter to use the default 192.168.0.40)
   (You can set $DEFAULT_SERVER_IP to another desired ip)

## Tests Performed

The script runs the following tests in sequence:

1. **Ping Test**: Basic connectivity and latency check
2. **Upload Test (TCP)**: Measures upload speed from client to server
3. **Download Test (TCP)**: Measures download speed from server to client
4. **UDP Test**: Measures jitter (latency variation) and packet loss

## Output Example

```
----------------------------------------------

 # SUMMARY

   UPLOAD........................152 Mbits/sec
   DOWNLOAD......................227 Mbits/sec
   PACKET LOSS (UDP).............0 %
   PING (Average Latency)........30.979 ms
   JITTER (Latency Variation)....0.113 ms

----------------------------------------------
```


## License

This script is released under the MIT License.