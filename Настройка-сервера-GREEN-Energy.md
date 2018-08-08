https://tecadmin.net/install-go-on-debian/ \
https://github.com/jollen/Hyperledger-Fabric-Install \
https://medium.com/coinmonks/step-by-step-towards-hyperledger-fabric-part-1-c867fc5fe18 \
https://blockchain-fabric.blogspot.com/2017/09/installation-of-hyperledger-fabric-v10.html

Installation of Hyperledger Fabric
   Now that we have installed all prerequisites, we can compile and install fabric. First, clone fabric repo.
```bash
 mkdir -p $GOPATH/src/github.com/hyperledger/
 cd $GOPATH/src/github.com/hyperledger/ 
 git clone https://github.com/hyperledger/fabric.git
```
   Reset commit level to fabric v1.0.2 (latest version when this article was written)
```bash
 cd fabric
 git reset --hard 5fb31ddd24d6441b0d499b9bb211632800044512
```
   Compile and install fabric
```bash
 make
```
   Verification by running end to end test
```bash
 cd examples/e2e_cli/ && ./network_setup.sh up
```
   On successful installation of fabric, we should see the following output as a result of above command execution.
===================== All GOOD, End-2-End execution completed =====================\
\
\
 _____   _   _   ____            _____   ____    _____ \
| ____| | \ | | |  _ \          | ____| |___ \  | ____| \
|  _|   |  \| | | | | |  _____  |  _|     __) | |  _| \
| |___  | |\  | | |_| | |_____| | |___   / __/  | |___ \
|_____| |_| \_| |____/          |_____| |_____| |_____| \
Set PATH environment variable to locate fabric executables \
```bash
 export PATH=$PATH:$GOPATH/src/github.com/hyperledger/fabric/build/bin/ 
```