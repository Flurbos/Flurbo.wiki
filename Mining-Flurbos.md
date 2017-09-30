# Windows  
## Flurbo-Qt  
### Running flurbo-qt
**_first time_**  
On first running the flurbo-qt application it will ask a location to store the wallet/blockchain info.  
on windows this is usually somehwere like: `C:\users\username\roaming\APPDATA\flurbo\`.  

The only file it doesn't create is `flurbo.conf`  
you will need to create this file yourself and fill it with the following;

```
rpcuser=WhateverHere
rpcpassword=Pu7tWh4atEverYouWan8therEBUTDONTUSETHIS
daemon=1
server=1
listen=1
#optional below
addnode=139.59.238.49
addnode=174.138.82.68
#thx ex_mac @bitcointalk.org
addnode=107.223.161.13:8333
addnode=129.13.252.36:32839
addnode=136.243.139.120:38992
addnode=139.59.238.49:8333
addnode=144.217.10.217:33640
addnode=174.138.82.68:8333
addnode=202.108.211.56:47779
addnode=47.89.252.244:16370
addnode=51.15.164.53
addnode=51.15.185.7:53694
addnode=72.36.89.11:57062
addnode=75.159.221.167:8333
addnode=75.177.145.243:8333
addnode=76.181.147.40:8333
addnode=86.11.223.241:8333
addnode=88.123.148.35:8333

```

once you have created that file re-start flurbo-qt, and your set :1st_place_medal:  


### Mining with flurbo-qt

To begin mining:  

click on `help->Debug window`  

Click on the 'Console' tab, then tobegin mining type the following;  
  
`setgenerate true -1`  
  
The above command will start mining at full power, you can check progress etc with  

`getmininginfo`  
  
or use `getinfo` to see how many blocks are mined etc.  

if you would like to end mining use `setgenerate false`   

if you would like to specify amount of cores then use `setgenerate true 2` for 2 cores..etc.  
theres many more commands check them out with `help`  

### Other info  
_More info soon_

_if you would like to submit a node to help support the network please contact me!!_  

## flurbod  
_More info soon_  
  
## flurbo-cli  
_More info soon_  
  
# Linux  
## Ubuntu 
_More info soon_

# Block Explorer

http://lpool.name/explorer/FLB

# Mining Pool

New Flurbo pool (sha256)
http://lpool.name/pool/FLB

-o stratum+tcp://sha.lpool.name:3333 -u <WALLET_ADDRESS> -p c=FLB,d=128

Big thanks to ex_mac @ Bitcointalk.org [ Bounty/Donate: FCQeVsBt2BEzErv6Bo2oEzxkYbpPSshxcS (FLB) ]
