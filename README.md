# ARP Spoofing & MITM Attack Tool

A Python script using the Scapy library to perform an ARP spoofing attack. This tool can place your machine in the middle of the traffic between a target device and the network gateway, enabling a Man-in-the-Middle (MITM) attack.

## Features

* Performs a two-way ARP spoofing attack against both the target and the gateway.
* Automatically enables IP forwarding on the system to allow traffic to pass through.
* Establishes a Man-in-the-Middle position to intercept network traffic.
* Includes a cleanup function that gracefully restores the victims' ARP tables on exit (Ctrl+C).

## Technologies Used

* Python
* Scapy

## Prerequisites

1.  **Root/Administrator Privileges**: The script must be run with `sudo` as it needs to send raw packets and modify system network settings.
2.  **IP Forwarding**: The script attempts to enable IP forwarding automatically. This is necessary to ensure the target device doesn't lose its internet connection during the attack.

## Setup and Usage

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/your-username/arp-spoof-mitm-tool.git](https://github.com/your-username/arp-spoof-mitm-tool.git)
    cd arp-spoof-mitm-tool
    ```

2.  **Install Dependencies:**
    ```bash
    pip install scapy
    ```

3.  **Run the Script:**
    Provide the IP address of the target device and the gateway (router).
    ```bash
    sudo python arp_spoofer.py --target <target_ip> --gateway <gateway_ip>
    ```
    The script will run continuously. To stop the attack and restore the network, press `Ctrl+C`.

## ⚖️ Ethical and Legal Disclaimer

This tool is for **educational purposes only** and should only be used in a controlled lab environment on networks you own or have explicit permission to test. Performing an ARP spoofing attack on a network without authorization is **highly illegal** and is a serious invasion of privacy. The author assumes no responsibility for any misuse or damage caused by this program.