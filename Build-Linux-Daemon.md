Build linux daemon
If you are looking for prebuilt daemon, you can download it from here

Tested on Ubuntu 16.04 but it will works on other debian based SO

sudo apt-get update

sudo apt-get install git build-essential libboost1.58-all-dev libssl-dev libdb5.3++-dev libminiupnpc-dev

git clone https://github.com/MamboCoin/MamboCoin

cd MamboCoin/src/

make -f makefile.unix

now run it with ./mambocoin

to edit the config run nano ~/.MamboCoin/MamboCoin.conf