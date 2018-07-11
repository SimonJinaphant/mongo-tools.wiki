*Note: You will not be able to build mongorestore on the Linux Subsystem in Windows, to use mongorestore please build on a full Linux machine*

## Installing and configuring Go
---

Follow the instructions here to install and setup Go

https://medium.com/@patdhlk/how-to-install-go-1-9-1-on-ubuntu-16-04-ee64c073cd79

## Obtaining SSL packages
---
Connecting to Azure Cosmos DB requires you to build the mongo-tools with SSL enable. You will have to install some missing Linux packages beforehand to ensure the SSL portion can build:

Run the following to install OpenSSL 

```
sudo apt-get install -y libssl-dev
```

Run the following to install pkg-config

```
sudo apt-get install -y pkg-config lxc-dev
```


## Setting up mongo-tools
---
Clone the mongo-tools repository into your machine and create a sub-directory call `bin` where your finished executable will be outputted to.

```
git clone https://github.com/SimonJinaphant/mongo-tools.git

cd mongo-tools

mkdir bin
```


## Building mongo-tools
---
Inside the repository, run the provided script which will automatically configure your GOPATH
```
. ./set_gopath.sh
```

To build mongo-tools with SSL just add a `--tag ssl` paramter to the go build

```
go build -o bin/mongoimport -tags ssl mongoimport/main/mongoimport.go
go build -o bin/mongorestore -tags ssl mongorestore/main/mongorestore.go
```

### References
- https://github.com/mongodb/mongo-tools/blob/master/README.md
- https://superuser.com/questions/371901/openssl-missing-during-configure-how-to-fix
- https://github.com/lxc/go-lxc/issues/54