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
* docker run [-e NODE_ENV='production' -e EXTENDED_PRIVATE_KEY='xprv9s21ZrQH143K2PUwyXsnipzQG6WB1WEEb63K4b3q1GEoQMwj8znBdPDB1G1dLpfWqcGktc5fN8qMeTueCbBa21o5Kp6Ha6XQ7AEdfGbJJYQ'] -p 3000:3000 bikedeed-node-server-docker
* in browser go to http://hostname:3000
