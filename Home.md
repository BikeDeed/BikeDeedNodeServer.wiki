Welcome to the BikeDeedNodeServer wiki!

* git clone https://github.com/BikeDeed/BikeDeedDapp.git
* git clone https://github.com/BikeDeed/BikeDeedNodeServer.git
* cd BikeDeedApp
* npm install
* sudo npm install -g truffle
* truffle compile
* cd ../BikeDeedNodeServer
* ./copybikedeedresources.sh
* sudo docker build -t bikedeed-node-server-docker .
* docker image ls
* docker run [-e NODE_ENV='production'] -p 3000:3000 bikedeed-node-server-docker
* in browser go to http://hostname:3000
