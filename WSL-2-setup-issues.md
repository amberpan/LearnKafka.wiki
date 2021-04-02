### Connect from Windows machine to kafka server running on WSL
Execute below command to create port mapping with WSL servers:

More details on: https://docs.microsoft.com/en-us/windows/wsl/compare-versions#accessing-a-wsl-2-distribution-from-your-local-area-network-lan

`netsh interface portproxy add v4tov4 listenport=9091 listenaddress=0.0.0.0 connectport=9091 connectaddress=192.168.101.1001`