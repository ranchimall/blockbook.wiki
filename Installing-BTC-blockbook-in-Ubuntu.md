# Guide to Install Bitcoin blockbook in Ubuntu

To install Bitcoin blockbook, you will need Ubuntu 18 LTS or higher.

Tested Ubuntu versions:
- [X] `Ubuntu 18.04.6 LTS`

## Prerequisite

### 1. Docker

Install docker using the [guides](https://docs.docker.com/desktop/install/linux-install/) below:
- [Ubuntu](https://docs.docker.com/desktop/install/ubuntu/)
- [Debian](https://docs.docker.com/desktop/install/debian/)

## Building the files
Build the files from scratch using the following steps

1. Clone blockbook git
```
git clone https://github.com/trezor/blockbook
```
(OR) Note: Can use RanchiMall's repository if needed
```
git clone https://github.com/ranchimall/blockbook
```

1. Go to `blockbook` directory
```
cd blockbook
```

1. Build the files
```
make all-bitcoin
```
Note: This step might take a few hours

1. The files are built in `blockbook/build` directory
```
cd build/
```

## Installing blockbook
After building the files from scratch using the steps given [above](#building-the-files), install the services using the following steps

1. Install btc backend service
```
sudo apt install ./backend-bitcoin_0.16.1-satoshilabs1_amd64.deb
```
**Note**: The file name `backend-bitcoin_0.16.1-satoshilabs1_amd64` might be different due to the build version. If so, change it accordingly.

1. Start the bitcoin backend service
```
sudo systemctl start backend-bitcoin.service 
```
Once bitcoin backend service is started, the blocks will start syncing. Wait until the sync is finished.

**Note**: To check status of your synchronizing, view the `debug.log` file in `/opt/coins/data/bitcoin/backend` directory.


Once the backend is synchronized, processed with the next step.

7. Install btc blockbook service
```
sudo apt install ./blockbook-bitcoin_0.0.6_amd64.deb
```
**Note**: The file name `blockbook-bitcoin_0.0.6_amd64` might be different due to the build version. If so, change it accordingly.

8. Start the bitcoin blockbook service
```
sudo systemctl start blockbook-bitcoin.service
```
Once bitcoin blockbook service is started, the blocks will start building in **RocksDB**. Wait until the process is finished.

**Note**: To check status of your synchronizing, view the `blockbook.INFO` file in `/opt/coins/blockbook/bitcoin/logs/` directory.

## View the blockbook webpage

9. The blockbook will be hosted in the following localhost port
```
https://stevejobs.ranchimall.net:9166/
```
