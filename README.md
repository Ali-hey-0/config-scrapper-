# Telegram Channel Config Scraper

## Overview

This Python script (`v2.py`) automates the extraction of proxy and VPN configuration links from multiple Telegram channels. It filters messages for lines starting with `vless://`, `vmess://`, or `ss://` and saves results to a file for quick configuration deployment or archiving.

## Features

- **Bulk Channel Support**: Scrapes a customizable list of Telegram channels.
- **Config Filtering**: Extracts only valid VPN/proxy configuration lines.
- **Error Handling**: Gracefully manages inaccessible or private channels.
- **Easy Output**: Writes filtered configs to `filtered_configs.txt`.

## Dependencies

- [Telethon](https://github.com/LonamiWebs/Telethon): Telegram client library for Python.

## Installation

1. **Clone Repository**:
    ```sh
    git clone https://github.com/<your-username>/<your-repo-name>.git
    cd <your-repo-name>
    ```

2. **Install Python Dependencies**:
    ```sh
    pip install telethon
    ```

3. **Obtain Telegram API Credentials**:
    - Get your `api_id` and `api_hash` from [my.telegram.org](https://my.telegram.org).
    - Replace the placeholders in `v2.py` (already present with example values).

## Usage

1. **Run the Script**:
    ```sh
    python v2.py
    ```

2. **First-Time Authentication**:
   - The script will prompt for Telegram login and code on first run (creates a local session file).

3. **Retrieving Configurations**:
    - After completion, view extracted links in `filtered_configs.txt`.

## Customization

- **Channel List**: Modify the `channels` array in `v2.py` to add or remove target channels.
- **Message Limit**: Adjust `message_limit` to check more/fewer past messages per channel.
- **Prefixes**: Change or extend the `prefixes` tuple to look for additional config types.

## File Overview

- `v2.py`: Main script for scraping and filtering.
- `filtered_configs.txt`: Output file containing config links.

## Disclaimer

- Ensure compliance with Telegram's terms and each channel's rules.
- This script is provided for research, educational, or personal VPN management purposes.

## License

MIT License. See [LICENSE](LICENSE) for details.
