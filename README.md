# Change DNS on Linux

This guide explains how to change the DNS servers for a network connection on Linux using `nmcli` (NetworkManager).

## View Network Connections

Display all available network connections:

```bash
nmcli connection show
```

Use the connection name from this list in the following steps.

## Configure DNS Servers

Replace `"NAME"` with the name of your network connection:

```bash
sudo nmcli con mod "NAME" ipv4.dns "8.8.8.8 1.1.1.1"
sudo nmcli con mod "NAME" ipv4.ignore-auto-dns yes
```

This example uses Google DNS (`8.8.8.8`) and Cloudflare DNS (`1.1.1.1`). The `ignore-auto-dns` setting prevents the connection from automatically using DNS servers provided by DHCP.

## Apply the Changes

Reconnect or activate the network connection:

```bash
sudo nmcli con up "NAME"
```

## Verify DNS Settings

Display the active DNS configuration:

```bash
nmcli dev show | grep DNS
```
