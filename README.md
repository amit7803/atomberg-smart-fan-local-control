# Atomberg Renesa Local Control Dashboard

A Flask-based web dashboard for controlling an Atomberg Renesa smart fan over the local network using UDP commands.

## Features

* Fan ON/OFF Control
* Speed Control (1-6)
* LED ON/OFF Control
* Local Network Communication
* No Cloud API Required
* Simple Web Interface

## Requirements

* Python 3.8+
* Flask
* Atomberg Renesa Fan connected to the same Wi-Fi network
* Fan IP Address

## Installation

Install Flask:

```bash
pip install flask
```

## Configuration

Edit the following variable in `app.py`:

```python
FAN_IP = "10.105.28.178"
```

Replace it with your Atomberg fan IP address.

## Running

Start the server:

```bash
python app.py
```

The dashboard will be available at:

```text
http://localhost:5000
```

or

```text
http://<your-computer-ip>:5000
```

## Supported Commands

### Power ON

```json
{"power": true}
```

### Power OFF

```json
{"power": false}
```

### Set Speed

```json
{"speed": 1}
{"speed": 2}
{"speed": 3}
{"speed": 4}
{"speed": 5}
{"speed": 6}
```

### LED ON

```json
{"led": true}
```

### LED OFF

```json
{"led": false}
```

## Network Details

### Fan Control Port

```text
5600/UDP
```

### Discovery Beacon Port

```text
5625/UDP
```

Example beacon:

```text
94a9904a7328_R1
```

## Architecture

```text
Browser
   │
   ▼
Flask Server
   │
   ▼
UDP Command
   │
   ▼
Atomberg Renesa Fan
```

## Notes

* Fan and server must be connected to the same local network.
* No internet connection is required.
* Commands are sent directly to the fan over UDP.
* This project uses Atomberg's local control capability and does not depend on cloud APIs.

