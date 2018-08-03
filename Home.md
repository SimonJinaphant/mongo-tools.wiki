# Preview Release
This mongo-tools repository contains modified versions of `mongorestore` and `mongoimport`. 

These modifications aim to improve the data migration experience for Azure Cosmos DB, features include:
- Enabling options to set the `Throughput` of a Cosmos DB collection, allowing for faster transfer rates
- Enabling options to specify the `Shard Key` to import data into a Sharded/Partitioned Cosmos DB collection
    - Enabling `Shard Key` also allows you to have an `Unlimited` sized collection compared to the 10 GB `Fixed` size collection
- Automatic scaling of Insertion Workers which are responsive to latency and document size
    - Allowing you to achieve near-optimal single-insert rates and avoid being excessively throttled when you exceed your allocated Request Units (RU)
- Other misc. settings configuration which works ideally for Azure Cosmos DB

## JSON/BSON Filesize restrictions
---
Azure Cosmos DB has a storage limit of 10 GB for data imports without a `Shard Key` speficied. Documents ingested into Azure Cosmos DB will increase in size due to how it is stored internally, thus there are some limits imposed on un-sharded collections in order for Cosmos DB to provide ideal performance.

- Any JSON/BSON file size larger than 2 Gigabytes will invoke a warning telling you to re-run the tool by specifying a `Shard Key`; this warning can be supressed with the `--ignoreSizeWarning` flag

- Any JSON/BSON file size larger than 4 Gigabytes will not be permitted unless you specify a `Shard Key`. You cannot suppress this warning.

For more information about choosing a `Shard Key` visit: 
- [Cosmos DB Documentation on Partitioning](https://docs.microsoft.com/en-us/azure/cosmos-db/partition-data)
- [Mongo DB documentation on Shard Keys](https://docs.mongodb.com/manual/sharding/#shard-keys)

## Obtaining the modified tools
---
To obtain the modified mongo-tools you can either download the binaries here:

- **Windows** : Download the `.exe` and the two `.dll`. [Need to find a way to package the .dll with the .exe]
 

Alternatively you can clone the repository and build the modified tools yourself:

- **Windows** : See [Building on Windows](https://github.com/SimonJinaphant/mongo-tools/wiki/Building-on-Windows)
- **Linux** : See [Building on Linux](https://github.com/SimonJinaphant/mongo-tools/wiki/Building-on-Linux)
    - *Important: You cannot build `mongorestore` on the Linux Subsystem in Windows, the subsystem does not support certain features the Golang compiler requires*

## Obtaining your Azure Cosmos DB credentials
---
Visit the [Azure Portal](https://ms.portal.azure.com) and navigate to your Azure Cosmos DB account. 

From the inner left navigation panel select `Connection String` and copy down the information listed under `Host`, `Port`, `Username`, and `Primary Password`.

Going forward, the following credentials will be used in the examples.

**Host**
```
cosmonauts.documents.azure.com
```
**Port**
```
10255
```

**Username**
```
cosmonauts
```

**Password** 
```
1aBcdEF2DhGKLoukjRWP0o6mZYOXTjhfQLJXla8PXBXH1Ca2oGIIlWHEi14nnn0OCTuinpmHyQum4UUPsiXId1==
```

## Running the modified tools
---
From the root of the mongo-tools directory run the following command

### Running mongoimport
---
**Windows**

```
.\bin\mongoimport.exe --host <host>:<port> -u <username> -p <primary password> --ssl --sslAllowInvalidCertificates --db <database> --collection <collection> --throughput <throughput> --shardKey <shardKey> <path to directory>
```

**Linux**

```
./bin/mongoimport --host <host>:<port> -u <username> -p <primary password> --ssl --sslAllowInvalidCertificates --db <database> --collection <collection> --throughput <throughput> --shardKey <shardKey> <path to directory>
```

### Running mongorestore
---
**Windows**

```
.\bin\mongorestore.exe --host <host>:<port> -u <username> -p <primary password> --ssl --sslAllowInvalidCertificates --throughput <throughput> --shardKey <shardKey> <path to directory>
```

**Linux**

```
./bin/mongorestore --host <host>:<port> -u <username> -p <primary password> --ssl --sslAllowInvalidCertificates --throughput <throughput> --shardKey <shardKey> <path to directory>
```

## Additional configurations
---
Allow the tools to print out extra information useful for debugging with the `-v` flag. You can increase the verbosity level by providing additional `v`. The maximum level verbosity level is achieved with the `-vvvv` flag

Use the `--drop` flag to drop an existing collection beforehand. You will need to run this flag if a database or collection with the same name already exist in your Cosmos DB account.

To disable Indexing for faster write speeds (of around 3x) at the trade off of slower queries until you re-enable indexing, use `--dropIndex` flag. You can re-enable indexing manually through the Azure Portal

To disable automatic scaling of `Insertion Workers` use `--disableWorkerScaling` flag.

To specify an amount of `Insertion Workers` to start off with use: 
- `--numInsertionWorkersPerCollection <int>` for mongorestore
- `--numInsertionWorkers <int>` for mongoimport

If you want to disable all Cosmos DB features and run the tool normally, specify the `--RunStockTool` flag