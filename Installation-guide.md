Welcome to the kvm wiki!




### Network-Manager

Network-Manager installed as a Snap, and the Snap's CLI plug has not been granted permissions. You can solve the problem by running 

```
snap plug network-manager:nmcli


snap connect network-manager:nmcli
```