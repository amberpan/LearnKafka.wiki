### Connect from Windows machine to kafka server running on WSL
Execute below command to create port mapping with WSL servers:

More details on: https://docs.microsoft.com/en-us/windows/wsl/compare-versions#accessing-a-wsl-2-distribution-from-your-local-area-network-lan

`netsh interface portproxy add v4tov4 listenport=9091 listenaddress=0.0.0.0 connectport=9091 connectaddress=172.17.135.146`

To get IP address of your Ubuntu machine, execute below command in Ubuntu shell:

`ip addr | grep eth0`

Provide the IP address in producer config in your code.

**Note:** After this, if you get `java.net.UnknownHostException: xxxx.localdomain` exception, edit your server properties and enable `listeners` property with below syntax

`listeners=PLAINTEXT://<ip_address>:<port_number>`

### Java setup
https://medium.com/@pierre.viara/install-java-on-windows-10-linux-subsystem-875f1f286ee8