# NEXORA VLAN Plan

## VLAN Summary

  --------------------------------------------------------------------------------------
            VLAN ID VLAN Name          Network           Default        Purpose
                                                         Gateway        
  ----------------- ------------------ ----------------- -------------- ----------------
                 10 ADMINISTRATION     192.168.10.0/24   192.168.10.1   Surat HQ
                                                                        administration

                 20 IT_DEPARTMENT      192.168.20.0/24   192.168.20.1   Surat HQ IT
                                                                        department

                 30 SERVER_NETWORK     192.168.30.0/24   192.168.30.1   Central server
                                                                        network

                 40 AHMEDABAD_BRANCH   192.168.40.0/24   192.168.40.1   Ahmedabad branch
                                                                        LAN

                 50 MUMBAI_BRANCH      192.168.50.0/24   192.168.50.1   Mumbai branch
                                                                        LAN
  --------------------------------------------------------------------------------------

## VLAN Distribution

-   VLANs 10, 20 and 30 are created at the Surat HQ and distributed to
    the HQ switches using VTP.
-   `NEXORA-HQ-SW1` operates as the VTP server.
-   `NEXORA-HQ-SW2` and `NEXORA-HQ-SW3` operate as VTP clients.
-   VLAN 40 is used at the Ahmedabad branch.
-   VLAN 50 is used at the Mumbai branch.
-   802.1Q trunks carry the required HQ VLANs between the HQ switches
    and the HQ router.

## Address Assignment

-   End devices use DHCP in the user and branch networks.
-   DHCP pools begin at `.100` in VLANs 10, 20, 40 and 50.
-   The central server uses a static address: `192.168.30.10/24`.
-   The server's default gateway is `192.168.30.1`.
-   DHCP relay is configured on the relevant router interfaces to
    forward client requests to the central server.

## Notes

This plan documents the VLAN and addressing design used in the NEXORA
Cisco Packet Tracer project. Refer to `IP-Addressing-Plan.xlsx` for WAN
link addressing and the infrastructure device inventory.
