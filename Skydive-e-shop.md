## Connectivity tester

1. Select two nodes + destination port like the packet injector
2. Create capture with the shortest path between the two nodes
3. start packet injection
4. verify whether a packet dropped and where

## VM and Container DHCP verifier

1. check that the interface receives an IPV4/IPV6 within a delay

## Openstack metadata verifier

1. start automatically a capture on VM boot
2. check metadata received within a delay
3. trigger an alert if no received
4. delete the capture