# Connection monitoring (alpha)

{% hint style="danger" %}
**Alpha feature**

Connection monitoring is part of the Defguard 2.3 alpha pre-release. It can change before the stable release. Test it on a non-production instance first. To get the alpha builds, see [Pre-production and development releases](../deployment-strategies/pre-production-and-development-releases.md).
{% endhint %}

{% hint style="warning" %}
**Availability**

This feature requires an Enterprise plan. See the [pricing page](https://defguard.net/pricing/) for details. Without an Enterprise license, you cannot turn on monitoring for a location, and the **Connection Monitoring** page shows **Connection Monitoring Unavailable** in place of the log.
{% endhint %}

Connection monitoring shows the network connections that go through your VPN Gateways. For each connection, you see which device opened it, where it went (address, port and protocol), and which [firewall rule](firewall/) allowed or blocked it. Use it to answer questions such as "Who connected to the database server today?" or "Why can this user not open the intranet?"

## Overview

You turn on connection monitoring for each location. Each Gateway of that location then watches the traffic on its WireGuard interface with its firewall: nftables on Linux, Packet Filter (PF) on FreeBSD. At the end of each stats period (30 seconds by default), the Gateway sends the connections it saw to Defguard Core. Core finds the VPN device that has the address of each connection, and stores the connection. You see the connections on the **Connection Monitoring** page, in the **Connection Log** table.

- A **blocked** connection is reported when the firewall drops its first packet.
- An **allowed** connection is reported after it ends, together with the data it transferred. A long connection, for example an SSH session that stays open all day, shows in the log only after it closes. If the Gateway restarts, or you turn off monitoring, while a connection is open, that connection is not reported.
  - On Linux, a closed TCP connection usually shows 2 to 3 minutes after it ends, because the kernel removes finished connections with a delay.
  - On FreeBSD, the Gateway checks the open connections every 5 seconds. The data counts come from the last check, so the data of the last seconds of a connection is not counted.

The Gateway merges similar connections from one stats period into one row. Similar connections have the same direction, status, protocol, source, destination, destination port and firewall rule. The **Count** column shows how many connections a row holds.

Connection monitoring does not replace the other logs. Use each for a different question:

| Page                                          | What it records                                                                                    |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| [Activity log](activity-log/)                 | Actions of users and administrators in Defguard, for example a client that connects to a location. |
| [VPN Overview](wireguard/network-overview.md) | Who is connected now, and how much data each user transferred.                                     |
| **Connection Monitoring**                     | Each connection through the VPN: destination, port, protocol, and the firewall decision.           |

## Before you start

You need:

- An Enterprise license.
- An administrator account in Defguard.
- Defguard Core and Defguard Gateway 2.3 alpha. An older Gateway does not send connections.
- A Gateway on Linux or FreeBSD.
- Firewall management on the Gateway. If you set `DEFGUARD_DISABLE_FW_MGMT` (see [Firewall implementation details](firewall/firewall-internals.md)), the Gateway sends no connections.

The [firewall](firewall/) of the location does not have to be enabled. Without firewall rules, the Gateway still records the connections, and the **Firewall rule** column shows **No rule**.

## Step 1: Turn on monitoring for a location

Connection monitoring is off by default for all locations. Do these steps for each location whose connections you want to see. You can do them only for a location that already exists: the **Add Location** wizard does not show this setting.

1. In the left menu, under **VPN**, click **Locations**.
2. In the row of the location, click the **⋯** button.
3. Click **Edit**.

<figure><img src="../.gitbook/assets/connection-monitoring-10-location-edit.png" alt="Locations page with Locations in the menu (1), the row menu button (2) and Edit (3) highlighted"><figcaption><p>Open the settings of a location</p></figcaption></figure>

4. Under **Connection Monitoring**, turn on **Enable Connection Monitoring**.
5. Click **Save changes**.

<figure><img src="../.gitbook/assets/connection-monitoring-11-location-switch.png" alt="Location settings with the Enable Connection Monitoring switch (4) and Save changes (5) highlighted"><figcaption><p>Turn on connection monitoring for the location</p></figcaption></figure>

Defguard Core tells all Gateways of the location to start monitoring. You do not have to restart them.

To stop monitoring, turn off **Enable Connection Monitoring** and click **Save changes**. The connections that are already in the log stay there until Defguard deletes them. See [Data retention](connection-monitoring.md#data-retention).

### Gateway in Docker Compose

If a Gateway runs in Docker Compose, do these steps so that the log shows how much data each connection transferred. Without them, the **Incoming** and **Outgoing** columns show 0.

1. In the `docker-compose.yaml` file of the Gateway, add the `sysctls` entry that the example shows.

```yaml
services:
  gateway:
    image: ghcr.io/defguard/gateway:<GATEWAY_TAG>
    cap_add:
      - NET_ADMIN
    sysctls:
      net.netfilter.nf_conntrack_acct: 1
    volumes:
      - ./.volumes/certs/gateway:/etc/defguard/certs
    ports:
      - "51820:51820/udp"
    environment:
      DEFGUARD_STATS_PERIOD: 10
      HEALTH_PORT: 55003
```

2. Start the Gateway again with the new configuration:

```bash
docker compose up -d
```

The `sysctls` entry turns on byte counting in the kernel connection tracking (conntrack accounting). A container cannot change this kernel setting, so you set it in the Compose file. A Gateway that runs directly on the host turns it on by itself.

### Keep one Gateway out of monitoring

You can set a Gateway to refuse monitoring, even when monitoring is on for its location. Use this for a host whose connections must not be recorded. Set one of these options in the configuration of the Gateway, and then restart the Gateway. See [Configuration](../deployment-strategies/configuration.md#gateway-deployment-parameters).

| Source               | Setting                                    |
| -------------------- | ------------------------------------------ |
| Command line         | `--disable-connection-monitor`             |
| Environment variable | `DEFGUARD_DISABLE_CONNECTION_MONITOR=true` |
| Configuration file   | `disable_connection_monitor = true`        |

The Defguard web UI does not show that a Gateway refuses monitoring. The Gateway writes a warning to its own log. See [Troubleshooting](connection-monitoring.md#troubleshooting).

### Firewall log interface on FreeBSD

On FreeBSD, the Gateway reads the firewall log from the `pflog0` interface, and creates the interface if it does not exist. If other software on the host uses `pflog0`, set a different interface with `pflog_ifname` (`DEFGUARD_PFLOG_IFNAME`, `--pflog-ifname`).

## Step 2: Open the connection log

1. In the left menu, under **VPN**, click **Connection Monitoring**.

<figure><img src="../.gitbook/assets/connection-monitoring-01-menu.png" alt="Left menu with Connection Monitoring under VPN highlighted"><figcaption><p>Open Connection Monitoring</p></figcaption></figure>

The **Connection Log** table shows the newest connections first. The page loads new connections every 30 seconds. Scroll down to load older connections.

## How to read the connection log

<figure><img src="../.gitbook/assets/connection-monitoring-02-log.png" alt="Connection Log table"><figcaption><p>The Connection Log table</p></figcaption></figure>

| Column            | What it shows                                                                                                                                                                                                          |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Timestamp**     | When the connection started. For a row with more than one connection, when the first one started.                                                                                                                      |
| **Status**        | **Allowed** or **Blocked**: the decision of the Gateway firewall.                                                                                                                                                      |
| **Source**        | The address that opened the connection.                                                                                                                                                                                |
| **Device**        | The VPN device that had the address of the connection when Core stored it. **Unknown device** means that no device in the location had this address, for example because the device was deleted.                       |
| **Direction**     | **Outbound**: a VPN device opened the connection. **Inbound**: a host in the network behind the Gateway opened a connection to a VPN device.                                                                           |
| **Gateway**       | The Gateway that reported the connection. **Deleted Gateway #N** means that the Gateway with ID N was deleted.                                                                                                         |
| **Protocol**      | **TCP**, **UDP**, **ICMP** or **ICMPv6**. Other protocols show their IANA protocol number.                                                                                                                             |
| **Port**          | The destination port. Protocols without ports, such as ICMP, show a dash.                                                                                                                                              |
| **Destination**   | The address that the connection went to.                                                                                                                                                                               |
| **Firewall rule** | The firewall rule that matched. **No rule** means that no rule matched, so the default policy of the location decided, or the location has no firewall. **Deleted rule #N** means that the rule with ID N was deleted. |
| **Location**      | The location of the Gateway.                                                                                                                                                                                           |
| **Incoming**      | The data that the VPN device received.                                                                                                                                                                                 |
| **Outgoing**      | The data that the VPN device sent.                                                                                                                                                                                     |
| **Count**         | The number of connections in the row. See [Overview](connection-monitoring.md#overview).                                                                                                                               |

To sort the table, click the **Timestamp**, **Incoming**, **Outgoing** or **Count** column header.

To hide columns or change their order, click the gear button to the right of **Filter connections**. In **Table settings**, clear the checkbox of a column to hide it, or drag a column to a new place.

## Step 3: Find connections

You can limit the log in three ways: search and a time range, a filter on one column, and the **Filter connections** window. The column filters and the window use the same filters, so a filter that you set in one also shows in the other.

### Search and time range

1. In **Search**, type part of an IP address, or part of the name of a device, location, Gateway or firewall rule. The search does not find user names. To find the connections of a user, use the **Users** filter in [Filter on more fields](connection-monitoring.md#filter-on-more-fields).
2. To show a time range, click **Select range**.

<figure><img src="../.gitbook/assets/connection-monitoring-03-search.png" alt="Connection Log with the Search field (1) and the Select range field (2) highlighted"><figcaption><p>Search (1) and Select range (2)</p></figcaption></figure>

3. Click a preset, for example **Last 3 months**, or select the start and end dates and times in the calendars.
4. Click **Apply**.

<figure><img src="../.gitbook/assets/connection-monitoring-04-range.png" alt="Date range picker with Last 3 months (3) and Apply (4) highlighted"><figcaption><p>Select a time range</p></figcaption></figure>

To show all dates again, click the range field, click **Reset**, and then click **Apply**.

### Filter one column

You can filter the **Status**, **Device**, **Direction**, **Gateway**, **Protocol**, **Firewall rule** and **Location** columns.

1. Click the filter icon in the column header, for example in **Status**.
2. Select one or more values, for example **Blocked**.
3. Click **Submit**.

<figure><img src="../.gitbook/assets/connection-monitoring-05-column-filter.png" alt="Status column filter with the filter icon (1), the Blocked option (2) and Submit (3) highlighted"><figcaption><p>Filter the Status column</p></figcaption></figure>

### Filter on more fields

This example finds the blocked connections to PostgreSQL servers, on port 5432.

1. Click **Filter connections**.

<figure><img src="../.gitbook/assets/connection-monitoring-06-filters-button.png" alt="Connection Log with the Filter connections button highlighted"><figcaption><p>Open the Filter connections window</p></figcaption></figure>

2. Next to **Status**, click **Blocked**.
3. In **Port**, type `5432`.
4. Click **Apply filters**.

<figure><img src="../.gitbook/assets/connection-monitoring-07-filters.png" alt="Filter connections window with Blocked (2), the Port field (3) and Apply filters (4) highlighted"><figcaption><p>Blocked connections to port 5432</p></figcaption></figure>

The window has these fields. A connection must match all the fields that you set.

| Field                                                                   | What to enter                                                                                                                                                                   |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Status**, **Direction**                                               | Click **All** or one value.                                                                                                                                                     |
| **Users**                                                               | One or more users. The log shows the connections of all devices of these users.                                                                                                 |
| **Devices**, **Gateway**, **Protocol**, **Location**, **Firewall rule** | One or more values from the list.                                                                                                                                               |
| **Source**, **Destination**                                             | IP addresses, networks and address ranges, separated by commas. Example: `10.0.0.0/24, 10.1.1.1-10.1.1.20`. The same format as the destinations of [firewall rules](firewall/). |
| **Port**                                                                | Destination ports and port ranges, separated by commas. Example: `22, 443, 8000-9000`.                                                                                          |

If a value has the wrong format, the field shows **Field is invalid**, and Defguard does not apply the filters.

### Remove filters

While a filter or a time range is set, **Reset all filters** shows next to the **Connection Log** title. Click it to remove all filters and the time range. It does not clear **Search**.

## Data retention

Defguard deletes old connections automatically. By default, it keeps connections for 30 days. This setting applies to all locations, and it is separate from the retention of VPN statistics. To change how long Defguard keeps connections:

1. In the left menu, click **Settings**.
2. On the **General** tab, click **Instance settings**.

<figure><img src="../.gitbook/assets/connection-monitoring-08-settings.png" alt="Settings page, General tab, with Settings in the menu (1) and the Instance settings card (2) highlighted"><figcaption><p>Open Instance settings</p></figcaption></figure>

3. Under **Connection Monitoring**, in **Logs purge threshold**, select how long to keep connections: 1, 7, 14, 30 or 90 days.
4. Click **Save changes**.

<figure><img src="../.gitbook/assets/connection-monitoring-09-retention.png" alt="Instance settings, Connection Monitoring section, with Logs purge threshold (3) and Save changes (4) highlighted"><figcaption><p>Set how long Defguard keeps connections</p></figcaption></figure>

You do not have to restart Defguard Core. The new value applies the next time Defguard deletes old connections.

**Logs purge frequency** sets how often Defguard deletes old connections, from every hour to every month. The default is 1 day. Defguard also deletes old connections each time Core starts.

If you turn off **Logs purge**, Defguard keeps all connections, and the database grows all the time.

## Troubleshooting

| What you see                                                                                                                                                                                       | Cause                                                                                                              | Fix                                                                                                                                                                                                                                                              |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Connection Monitoring Unavailable**: "Upgrade to the Enterprise plan to monitor connections reported by your Gateways."                                                                          | The instance has no active Enterprise license.                                                                     | Add an Enterprise license in **Settings** → **License**.                                                                                                                                                                                                         |
| The **Enable Connection Monitoring** switch is locked. | The instance has no active Enterprise license. | Add an Enterprise license in **Settings** → **License**. |
| The **Connection Log** is empty. | Monitoring is off for the location, the Gateways are older than 2.3, or the Gateways refuse monitoring. | Do [Step 1](connection-monitoring.md#step-1-turn-on-monitoring-for-a-location) for the location. Then look for the next two messages in the Gateway log. |
| The Gateway log shows `Core requested connection monitoring, but it is disabled on this Gateway`. | The Gateway is set to [refuse monitoring](connection-monitoring.md#keep-one-gateway-out-of-monitoring). | Remove `DEFGUARD_DISABLE_CONNECTION_MONITOR` or `disable_connection_monitor` from the Gateway configuration, and restart the Gateway. |
| The Gateway log shows `Core requested connection monitoring, but it needs firewall management, which is disabled on this Gateway`. | `DEFGUARD_DISABLE_FW_MGMT` is set on the Gateway. | Remove `DEFGUARD_DISABLE_FW_MGMT` from the Gateway configuration, and restart the Gateway. |
| The Gateway log shows `Failed to start connection monitoring: <error>`.                                                                                                                            | The Gateway cannot read the firewall log of the host.                                                              | Read the error. Make sure that the Gateway runs with the `NET_ADMIN` capability (Linux) or as root (FreeBSD).                                                                                                                                          |
| The Gateway log shows `Failed to enable conntrack accounting in /proc/sys/net/netfilter/nf_conntrack_acct: <error>. Traffic counters will not be available.` **Incoming** and **Outgoing** show 0. | The Gateway cannot turn on conntrack accounting, for example because it runs in a container.                       | In Docker Compose, add the `sysctls` entry from [Step 1](connection-monitoring.md#gateway-in-docker-compose). On a host, run `sysctl -w net.netfilter.nf_conntrack_acct=1` as root, and add the setting to a file in `/etc/sysctl.d/` to keep it after a reboot. |
| An allowed connection is not in the log.                                                                                                                                                           | The Gateway reports an allowed connection only after the connection ends. A connection that was open while the Gateway restarted is not reported. | Wait until the connection closes. On Linux, wait 3 more minutes.                                                                                                                                                                                                                                |
| **Unknown device** in the **Device** column.                                                                                                                                                       | No device in the location had the address of the connection when Core stored it.                                   | Check the address in the **Source** or **Destination** column. The device can be deleted, or the address can belong to a host that is not a VPN device.                                                                                                          |
| **No rule** in the **Firewall rule** column.                                                                                                                                                       | No firewall rule matched, so the default policy of the location decided. Or the location has no firewall.          | To control this traffic, add a [firewall rule](firewall/) for the destination.                                                                                                                                                                                   |
| **Field is invalid** in the **Filter connections** window.                                                                                                                                         | The value in **Source**, **Destination** or **Port** has the wrong format.                                         | Use the formats from [Filter on more fields](connection-monitoring.md#filter-on-more-fields).                                                                                                                                                                    |
