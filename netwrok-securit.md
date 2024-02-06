![image](https://github.com/archie-archana/assignemnts/assets/140914702/8fecc2dc-57aa-4dc1-bf8c-3a69fe50b194)
Router(config-if)#ip address 192.168.2.1 255.255.255.0
Router(config-if)#no shutdown 
Router(config-if)#do write memory
Building configuration...
[OK]
Router(config-if)#ip dhcp pool LAN1
Router(dhcp-config)#network 192.168.2.1 255.255.255.0
Router(dhcp-config)#exit
Router(config)#



port security

### Switch>enable

### Switch#show port-security inter fa0/1
Port Security              : Disabled
Port Status                : Secure-down
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 0
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 0000.0000.0000:0
Security Violation Count   : 0
### Switch#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
### Switch(config)#inter fa0/1
### Switch(config-if)#switchport mode access
Switch(config-if)#switchport port-security violation?
violation  
Switch(config-if)#switchport port-security violation
% Incomplete command.
### Switch(config-if)#switchport port-security violation?
violation  
Switch(config-if)#switchport port-security violation ?
  protect   Security violation protect mode
  restrict  Security violation restrict mode
  shutdown  Security violation shutdown mode
### Switch(config-if)#switchport port-security violation ?
  protect   Security violation protect mode
  restrict  Security violation restrict mode
  shutdown  Security violation shutdown mode
### Switch(config-if)#switchport port-security violation shutdown
### Switch(config-if)#switchport port-security maximum 1
### Switch(config-if)#switchport port-security ?
  aging        Port-security aging commands
  mac-address  Secure mac address
  maximum      Max secure addresses
  violation    Security violation mode
  <cr>
### Switch(config-if)#switchport port-security mac-address ?
  H.H.H   48 bit mac address
  sticky  Configure dynamic secure addresses as sticky
### Switch(config-if)#switchport port-security mac-address sticky
### Switch(config-if)#end
Switch#
%SYS-5-CONFIG_I: Configured from console by console

Switch#
Switch#






vpn 

Router(config-if)#
%LINK-5-CHANGED: Interface Tunnel1, changed state to up

Router(config-if)#ip address 172.166.1.1 255.255.0.0
Router(config-if)#tunnel source FastEthernet0/1
%ERROR: Source interface does not exist.
Router(config-if)#ip address 172.16.1.1 255.255.0.0
Router(config-if)#tunnel source GigabitEthernet0/0/1
Router(config-if)#tunnel destination 2.0.0.2
Router(config-if)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface Tunnel1, changed state to up
no shut
Router(config-if)#



Router(config)#interface tunnel 2

Router(config-if)#
%LINK-5-CHANGED: Interface Tunnel2, changed state to up
ip address 172.16.1.2 255.255.255.0
Router(config-if)#tunnel GigabitEthernet0/0/1
                         ^
% Invalid input detected at '^' marker.
	
Router(config-if)#tunnel source GigabitEthernet0/0/1
Router(config-if)#tunnel destination 1.0.0.2
Router(config-if)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface Tunnel2, changed state to up
no shut
Router(config-if)#


