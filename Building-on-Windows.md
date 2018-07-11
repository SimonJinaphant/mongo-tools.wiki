## Installing and configuring Go
---
Install the latest version of Go, it should default installations to: `C:\Go`

https://dl.google.com/go/go1.10.2.windows-amd64.msi

After installation check that your Environment Variable `PATH` also contains
`C:\Go\bin`

## Obtaining SSL libraries
---
Connecting to Azure Cosmos DB requires you to build the mongo-tools with SSL enable. You will have to install some missing Windows libraries beforehand to ensure the SSL portion can build:

First, install the latest msys2 to `C:\msys64`

http://repo.msys2.org/distrib/x86_64/msys2-x86_64-20161025.exe

Once msys2 finishes installtion, open the msys2 64-bit prompt and type the folloing to install gcc

```
pacman -S mingw-w64-x86_64-toolchain
```

From a fresh windows `Command Prompt` **running as Administrator**, copy the SSL binaries to the lib folder

```
xcopy C:\msys64\mingw64\bin\ssleay32.dll C:\msys64\mingw64\lib\
xcopy C:\msys64\mingw64\bin\libeay32.dll C:\msys64\mingw64\lib\
```

After installation check that your Environment Variable `PATH` also contains
`C:\msys64\mingw64\bin`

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
set_gopath.bat
```

To build mongo-tools with SSL just add a `--tag ssl` paramter to the go build

```
go build -o .\bin\mongoimport.exe -tags ssl .\mongoimport\main\mongoimport.go
go build -o .\bin\mongorestore.exe -tags ssl .\mongorestore\main\mongorestore.go
```