# Cisco Prefix-List Generator

A simple Python script designed to automatically generate Cisco
IOS prefix-list configurations from a text file.

## Overview

While remediating my network infrastructure, I found it tedious
and time-consuming to manually create Cisco prefix-lists,
especially when working with 20, 30, or more network prefixes.

To simplify the process, I created this Python script to
automatically generate prefix-list configurations from a
simple text file.

Instead of manually writing each prefix-list entry, simply
provide a list of network prefixes and let the script do
the work.

## How It Works

Creating a prefix-list couldn't be simpler!

1. Add your network prefixes to the `prefixes.txt` file.
2. Execute the `prefix-list.py` Python script.
3. Open the generated `prefix_list_config.txt` file.
4. Copy the configuration to your Cisco network devices.

## Example Input

Add your network prefixes to `prefixes.txt`, one prefix per line.

```text
10.10.0.0/16
10.20.0.0/16
172.16.10.0/24
172.16.20.0/24
192.168.100.0/24
```

## Running the Script

Execute the script using Python 3:

```bash
python3 prefix-list.py
```

## Output

The script generates a configuration file named:

`prefix_list_config.txt`

This file contains the generated Cisco prefix-list
configuration, ready for review and deployment.

## Requirements

- Python 3
- A text file containing network prefixes
- No NetBox or external inventory system required

## Files

| File | Description |
|------|-------------|
| `prefix-list.py` | Python script that generates the prefix-list configuration |
| `prefixes.txt` | Input file containing network prefixes |
| `prefix_list_config.txt` | Generated Cisco prefix-list configuration |
| `README.md` | Script documentation |

## Notes

- Enter one network prefix per line in the input file.
- Review the generated configuration before deploying it.
- Verify that the generated prefix-list meets your routing requirements.

## Purpose

The goal of this script is simple: eliminate repetitive
configuration work, reduce manual errors, and make creating
large Cisco prefix-lists faster and easier.
