# SONiC OS — LAG / interface bonding demo in GNS3

## Purpose

This section demonstrates how to use **two SONiC OS devices** inside **GNS3** to simulate  
**interface bonding (LAG)** according to the IEEE **802.1AX** standard  
(https://1.ieee802.org/tsn/802-1ax-rev/).

The goal is to create a **Link Aggregation Group (LAG)** consisting of **two physical interfaces**  
that operate as **one logical bonded link**.  
This setup is commonly used to increase throughput and provide link redundancy between switches.

## Prerequisites

1. Install GNS3
Download and install GNS3 for your platform:  
https://www.gns3.com/software/download

1. Download SONiC OS Appliance (Version 202505)
You can get the SONiC OS appliance for GNS3 using this script:  
https://sonic.software/download-gns3a.sh
```
curl https://sonic.software/download-gns3a.sh | bash -s -- 202505
```

1. Import the Appliance
Follow the official GNS3 documentation for importing appliances:  
https://docs.gns3.com/docs/using-gns3/beginners/import-gns3-appliance/


## Topology

Create the following simple topology with **two SONiC OS switches** connected by  
**two physical links**, which will be used for bonding.

Ensure that you connect Ethernet0 with Ethernet0 and Ethernet1 with Ethernet1

```text
 +-----------+                       +-----------+
 |   sonic1  |                       |   sonic2  |
 |           |                       |           |
 |  Ethernet0 ------------------------ Ethernet0 |
 |  Ethernet1 ------------------------ Ethernet1 |
 +-----------+                       +-----------+
```

## LAG configuration

1. **Log in to each SONiC OS switch**  
   - Default username: `admin`  
   - Default password: `YourPaSsWoRd`
   
   Login as SU
   ```bash
   sudo su -
   ```

1. **Apply configuration to each switch**  
   - Replace **sonic1** default configuration and copy and paste the contents of [sonic1.config](sonic1.config) into `/etc/sonic/config_db.json`.  
   - Replace **sonic2**\, default configuration and copy and paste the contents of [sonic2.config](sonic2.config) into `/etc/sonic/config_db.json`. 
    
   Apply it by the following command (on each switch):
   ```bash
   config reload -y -f
   ```
   Then logout and login, and you should see new hostname set on switch:
   ```bash
   exit
   sudo su - 
   ```

After applying the configurations, both routers will have LAG bonding configured, IP addresses assigned, 
and will be ready for connectivity and failover testing.

## Check Connectivity

After applying the configurations on both SONiC devices, verify that the bonded link and IP connectivity are working correctly.

1. Run the following command on **each switch**:

    Note than you will see Ethernet0 and Ethernet4 (instead of Ethernet1), because interfaces are logically connected to be 40G (4x10G), hence they are numbered differently on gns3
    ```bash
    root@sonic1:~# show interfaces portchannel 
    Flags: A - active, I - inactive, Up - up, Dw - Down, N/A - not available,
           S - selected, D - deselected, * - not synced
      No.  Team Dev       Protocol     Ports
    -----  -------------  -----------  -------------------------
       01  PortChannel01  LACP(A)(Up)  Ethernet0(S) Ethernet4(S)
    ```

1. Ping between devices

    To verify end-to-end IP connectivity over the bonded link, run the following commands.
    - From **sonic1** → **sonic2**:
    ```bash
    root@sonic1:~# ping 192.168.0.2
    PING 192.168.0.2 (192.168.0.2) 56(84) bytes of data.
    64 bytes from 192.168.0.2: icmp_seq=1 ttl=64 time=0.781 ms
    64 bytes from 192.168.0.2: icmp_seq=2 ttl=64 time=0.940 ms
    64 bytes from 192.168.0.2: icmp_seq=3 ttl=64 time=1.16 ms
    64 bytes from 192.168.0.2: icmp_seq=4 ttl=64 time=1.47 ms
    ```
    - From **sonic2** → **sonic1**:
   ```bash
   root@sonic2:~# ping 192.168.0.1
   PING 192.168.0.1 (192.168.0.1) 56(84) bytes of data.
   64 bytes from 192.168.0.1: icmp_seq=1 ttl=64 time=0.747 ms
   64 bytes from 192.168.0.1: icmp_seq=2 ttl=64 time=1.10 ms
   64 bytes from 192.168.0.1: icmp_seq=3 ttl=64 time=1.13 ms
   64 bytes from 192.168.0.1: icmp_seq=4 ttl=64 time=0.756 ms
   ```

## Testing Redundancy


To ensure the LAG bonding provides link redundancy, you can simulate a failure of one of the physical
links and verify that traffic continues to flow through the remaining active link.

1. Disable one physical interface

   On **sonic1** or **sonic2**, disable `Ethernet0` or `Ethernet4` :
   ```bash
   config interface shutdown Ethernet0
   ```
   Alternative: Suspend or remove the link in GNS3
   - Right-click the link between the two devices and select Suspend/Delete.
    
   You should see output similar to the following:
   ```bash
    root@sonic1:~# show interfaces portchannel 
    Flags: A - active, I - inactive, Up - up, Dw - Down, N/A - not available,
           S - selected, D - deselected, * - not synced
      No.  Team Dev       Protocol     Ports
    -----  -------------  -----------  -------------------------
       01  PortChannel01  LACP(A)(Up)  Ethernet4(S) Ethernet0(D)
   ```
   
1. Test Connectivity

    To verify end-to-end IP connectivity over the bonded link, run the following commands.
    - From **sonic1** → **sonic2**:
    ```bash
    root@sonic1:~# ping 192.168.0.2
    PING 192.168.0.2 (192.168.0.2) 56(84) bytes of data.
    64 bytes from 192.168.0.2: icmp_seq=1 ttl=64 time=0.781 ms
    64 bytes from 192.168.0.2: icmp_seq=2 ttl=64 time=0.940 ms
    64 bytes from 192.168.0.2: icmp_seq=3 ttl=64 time=1.16 ms
    64 bytes from 192.168.0.2: icmp_seq=4 ttl=64 time=1.47 ms
    ```
    - From **sonic2** → **sonic1**:
   ```bash
   root@sonic2:~# ping 192.168.0.1
   PING 192.168.0.1 (192.168.0.1) 56(84) bytes of data.
   64 bytes from 192.168.0.1: icmp_seq=1 ttl=64 time=0.747 ms
   64 bytes from 192.168.0.1: icmp_seq=2 ttl=64 time=1.10 ms
   64 bytes from 192.168.0.1: icmp_seq=3 ttl=64 time=1.13 ms
   64 bytes from 192.168.0.1: icmp_seq=4 ttl=64 time=0.756 ms
   ```
   
   Ping should still succeed because second interface is still active in the bonding interface.

1. Restore the interface
    ```bash
    config interface startup Ethernet0
    ```

You can try to re-enable the first port, diable the second and test again.
If you disable both ports, you will see that the connection no longer works.
