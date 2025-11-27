# MikroTik CHR — LAG / interface bonding demo in GNS3

## Purpose

This section demonstrates how to use **two MikroTik CHR OS devices** inside **GNS3** to simulate  
**interface bonding (LAG)** according to the IEEE **802.1AX** standard  
(https://1.ieee802.org/tsn/802-1ax-rev/).

The goal is to create a **Link Aggregation Group (LAG)** consisting of **two physical interfaces**  
that operate as **one logical bonded link**.  
This setup is commonly used to increase throughput and provide link redundancy between switches.

## Prerequisites

1. Install GNS3
Download and install GNS3 for your platform:  
https://www.gns3.com/software/download

1. Download MikroTik CHR Appliance (Version 7.16)
You can get the MikroTik CHR appliance for GNS3 here:  
https://gns3.com/marketplace/appliances/mikrotik-cloud-hosted-router

1. Import the Appliance
Follow the official GNS3 documentation for importing appliances:  
https://docs.gns3.com/docs/using-gns3/beginners/import-gns3-appliance/


## Topology

Create the following simple topology with **two MikroTik CHR switches** connected by  
**two physical links**, which will be used for bonding.

Ensure that you connect ether1 with ether1 and ether2 with ether2

```text
 +-----------+                       +-----------+
 |   chr1    |                       |   chr2    |
 |           |                       |           |
 |  ether1 ------------------------------ ether1 |
 |  ether2 ------------------------------ ether2 |
 +-----------+                       +-----------+
```

## LAG configuration

1. **Log in to each MikroTik CHR switch**  
   - Default username: `admin`  
   - Default password: *(empty)*  
   - On first login you will be prompted to set a new password, choose any password you prefer.

1. **Apply configuration to each switch**  
   - On **chr1**, copy and paste the contents of [chr1.config](chr1.config) into the terminal.  
   - On **chr2**, copy and paste the contents of [chr2.config](chr2.config) into the terminal.

After applying the configurations, both routers will have LAG bonding configured, IP addresses assigned, 
and will be ready for connectivity and failover testing.

## Check Connectivity

After applying the configurations on both MikroTik CHR devices, verify that the bonded link and IP connectivity are working correctly.

1. Run the following command on **each switch**:

    ```rsc
    /interface bonding monitor bond1
    ```
    
    You should see output similar to the following:
    
    ```
                        mode: 802.3ad
                active-ports: ether1,ether2
              inactive-ports: 
              lacp-system-id: 0C:1E:11:B0:00:00
        lacp-system-priority: 65535
      lacp-partner-system-id: 0C:F7:93:C4:00:00
    -- [Q quit|D dump|C-z pause]
    ```

1. Ping between devices

    To verify end-to-end IP connectivity over the bonded link, run the following commands.
    - From **chr1** → **chr2**:
    ```rsc
    /ping 192.168.0.2
    ```
        
     You should see output similar to the following:
     ```
     SEQ HOST                                     SIZE TTL TIME       STATUS                          
     _0 192.168.0.2                                56  64 607us     
     1 192.168.0.2                                56  64 936us     
     2 192.168.0.2                                56  64 711us     
     3 192.168.0.2                                56  64 739us     
     4 192.168.0.2                                56  64 1ms75us
     ```
       
    - From **chr2** → **chr1**:
    ```rsc
    /ping 192.168.0.1
    ```
      
     You should see output similar to the following:
     ```
     SEQ HOST                                     SIZE TTL TIME       STATUS                          
     0 192.168.0.1                                56  64 991us     
     1 192.168.0.1                                56  64 932us     
     2 192.168.0.1                                56  64 1ms34us   
     3 192.168.0.1                                56  64 689us     
     4 192.168.0.1                                56  64 939us  
     ```
   
## Testing Redundancy

To ensure the LAG bonding provides link redundancy, you can simulate a failure of one of the physical
links and verify that traffic continues to flow through the remaining active link.

1. Disable one physical interface

   On **chr1** or **chr2**, disable `ether1` or `ether2` :
   ```rsc
   /interface disable ether1
   ```
   Alternative: Suspend or remove the link in GNS3
   - Right-click the link between the two devices and select Suspend/Delete.

   ```rsc
   /interface bonding monitor bond1
   ```
   You should see output similar to the following:
    
   ```
                       mode: 802.3ad
            active-ports: ether2
          inactive-ports: ether1
          lacp-system-id: 0C:F7:93:C4:00:00
   lacp-system-priority: 65535
   lacp-partner-system-id: 0C:1E:11:B0:00:00
   ```
   
1. Test Connectivity

   - From **chr1** → **chr2**:
   ```rsc
   /ping 192.168.0.2
   ```
   
     You should see output similar to the following:
     ```
     SEQ HOST                                     SIZE TTL TIME       STATUS                          
     _0 192.168.0.2                                56  64 607us     
     1 192.168.0.2                                56  64 936us     
     2 192.168.0.2                                56  64 711us     
     3 192.168.0.2                                56  64 739us     
     4 192.168.0.2                                56  64 1ms75us
     ```
   
   - From **chr2** → **chr1**:
   ```rsc
   /ping 192.168.0.1
   ```
   
     You should see output similar to the following:
     ```
     SEQ HOST                                     SIZE TTL TIME       STATUS                          
     0 192.168.0.1                                56  64 991us     
     1 192.168.0.1                                56  64 932us     
     2 192.168.0.1                                56  64 1ms34us   
     3 192.168.0.1                                56  64 689us     
     4 192.168.0.1                                56  64 939us  
     ```
   
   Ping should still succeed because second interface is still active in the bonding interface.

1. Restore the interface
    ```rsc
    /interface enable ether1
    ```

You can try to re-enable the first port, diable the second and test again.
If you disable both ports, you will see that the connection no longer works.
