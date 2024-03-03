Welcome to the day-to-day office work related information wiki!

Docker:
To build: docker-compose -f ./docker-compose.yaml build
Ex: docker-compose.exe -f docker-compose-build-module-windows.yaml build module_windows_x64_servercore 
Ex: docker-compose.exe -f docker-compose-build-module-linux.yaml up -d module_linux_x64_ubuntu

To push: docker-compose -f ./docker-compose.yaml push

To Start: docker-compose -f ./docker-compose.yaml up -d
docker-compose.exe -f docker-compose-build-module-linux.yaml up -d module_linux_x64_ubuntu

To Stop: docker-compose -f ./docker-compose.yaml down
Ex: docker-compose.exe -f docker-compose-build-module-linux.yaml down)




*****************************************************************************

Moby Runtime commands
**********************
docker -H npipe:////./pipe/iotedge_moby_engine images

docker -H npipe:////./pipe/iotedge_moby_engine logs edgeAgent

docker -H npipe:////./pipe/iotedge_moby_engine ps

docker -H npipe:////./pipe/iotedge_moby_engine images

docker -H npipe:////./pipe/iotedge_moby_engine logs --since 30 --tail 60 edgeAgent

docker -H npipe:////./pipe/iotedge_moby_engine exec -it 492a650d3a72 cmd

Search images 
~~~~~~~~~~~~~

docker images | grep iotview 


DOCKER IMAGES
~~~~~~~~~~~~~~

C:\Windows\system32>docker images
