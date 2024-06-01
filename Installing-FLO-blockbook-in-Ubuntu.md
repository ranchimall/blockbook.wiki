# Guide to Install FLO blockbook in Ubuntu

To install FLO blockbook, you will need Ubuntu 18 LTS or higher.

Tested Ubuntu versions:
- [X] `Ubuntu 18.04.6 LTS`

Todo

- Mention the location of systemd files
- Mention the command for testnet build

## Prerequisite

### 1. Docker

Install docker using the [guides](https://docs.docker.com/desktop/install/linux-install/) below:
- [Ubuntu](https://docs.docker.com/desktop/install/ubuntu/)
- [Debian](https://docs.docker.com/desktop/install/debian/)

## Building the files
You can either build the files from scratch using the following steps 
(or) download pre-built files from [releases](https://github.com/ranchimall/blockbook/releases) and skip to [Install](#installing-blockbook)

1. Clone blockbook git
```
git clone https://github.com/ranchimall/blockbook
```
(OR) Note: Can use RanchiMall's repository if needed
```
git clone https://github.com/ranchimall/blockbook
```

2. Go to `blockbook` directory
```
cd blockbook
```

3. Build the files
```
make all-flo
```
Note: This step might take a few hours

**Note:** For development/debugging purpose, using `deb` instead of `all` will build the files faster (~15mins), but not recommended for production purpose. Run the following to build both backend and blockbook.
```
make deb-flo
```
(or) Run the following commands separately as required.
```
make deb-backend-flo
make deb-blockbook-flo
```

4. The files are built in `blockbook/build` directory
```
cd build/
```

## Installing blockbook
You can either build the files from scratch using the steps given [above](#building-the-files) or download pre-built files from [releases](https://github.com/ranchimall/blockbook/releases)

5. Install flo backend service
```
sudo apt install ./backend-flo_0.15.1.1-satoshilabs-1_amd64.deb
```
**Note**: The file name `backend-flo_0.15.1.1-satoshilabs-1_amd64` might be different due to the build version. If so, change it accordingly.

6. Start the flo backend service
```
sudo systemctl start backend-flo.service 
```
Once flo backend service is started, the blocks will start syncing. Wait until the sync is finished.

**Note**: To check status of your synchronizing, view the `debug.log` file in `/opt/coins/data/flo/backend` directory.


Once the backend is synchronized, processed with the next step.

7. Install flo blockbook service
```
sudo apt install ./blockbook-flo_0.4.0_amd64.deb
```
**Note**: The file name `blockbook-flo_0.4.0_amd64` might be different due to the build version. If so, change it accordingly.

8. Start the flo blockbook service
```
sudo systemctl start blockbook-flo.service
```
Once flo blockbook service is started, the blocks will start building in **RocksDB**. Wait until the process is finished.

**Note**: To check status of your synchronizing, view the `blockbook.INFO` file in `/opt/coins/blockbook/flo/logs/` directory.

## View the blockbook webpage

9. The blockbook will be hosted in the following localhost port
```
https://localhost:9166/
```
