Welcome to the kvm wiki!




### Network-Manager

Network-Manager installed as a Snap, and the Snap's CLI plug has not been granted permissions. You can solve the problem by running 

```
snap plug network-manager:nmcli


snap connect network-manager:nmcli
```


### Find your Ethernet device names
Type the following command and then note down Ethernet name:

```
nmcli connection show --active

NAME          UUID                                  TYPE      DEVICE  
docker0       c96f7dea-7df0-48f1-8d3c-3c25efee18b0  bridge    docker0 
netplan-eno1  e9a93624-2f7f-339f-aef2-6e62c1062c08  ethernet  eno1    
netplan-eno2  b5dc78aa-8d4e-3f6b-adbb-8149b7681a99  ethernet  eno2    
virbr0        e4f5c784-558f-4883-a727-ca9e966223b1  bridge    virbr0  
```




