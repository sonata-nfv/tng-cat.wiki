In this page, examples are provided for the usage of the 5GTANGO Catalogue. Below, a brief description of the endpoints is given with meticulous examples are provided.

## Descriptors ##

 The table summarizes the usage of 5GTANGO Catalogue, in terms of creating, retrieving, updating and deleting descriptors.

| Action | HTTP Method | Endpoint |
| -------------------------- | -------- | --------------------------------------- |
| List all the available descriptors | `GET` | `/api/catalogues/v2/{collection}` |
| List all descriptors matching a specific filter(s)  | `GET` | `/api/catalogues/v2/{collection}?{attributeName}={value}` |
| List only the last version for all descriptors | `GET` | `/api/catalogues/v2/{collection}?version=last` |
| List a descriptor using the UUID | `GET` | `/api/catalogues/v2/{collection}/{id}` |
| Store a descriptor in the Catalogue | `POST` | `/api/catalogues/v2/{collection}` |
| Update a descriptor using the naming triplet, i.e., name, vendor & version | `PUT` | `/api/catalogues/v2/{collection}` |
| Update a descriptor using the UUID | `PUT` | `/api/catalogues/v2/{collection}/{id}` |
| Set status of a descriptor using the UUID | `PUT` | `/api/catalogues/v2/{collection}/{id}` |
| Delete a descriptor using the naming triplet, i.e., name, vendor & version | `DELETE` | `/api/catalogues/v2/{collection}` |
| Delete a descriptor using the UUID | `DELETE` | `/api/catalogues/v2/{collection}/{id}` |

where {`collection`} is one of `network-services`, `vnfs`, `packages`, `slas/template-descriptors`, `tests`, `nsts`, `policies`, denoting the MongoDB collection of each grouping. More specifically, examples are provided below

### Method POST:

To upload a descriptor, you can use

```sh
curl -X POST --data-binary @nsd_example.yml -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/network-services
```
```sh
curl -X POST --data-binary @vnfd_example.yml -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/vnfs
```
```sh
curl -X POST --data-binary @pd_example.yml -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/packages
```
```sh
curl -X POST --data-binary @sla-template-example.yml -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/slas/template-descriptors
```
```sh
curl -X POST --data-binary @test-descriptor-example.yml -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/tests
```
```sh
curl -X POST --data-binary @slice-template-example.yml -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/nsts
```
```sh
curl -X POST --data-binary @pld_example.yml -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/policies
```

The `Content-Type' header is substantially correlated with the format of the uploaded descriptor. For uploading a .json file, `Content-Type' should be `"Content-type:application/json"`. The uploaded file should be in the current directory and configured in the `--data-binary` field. The descriptor examples, which are mentioned in the examples above, are included in the `samples/` folder.

### Method GET

To receive all descriptors you can use

```sh
curl -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/network-services
```
```sh
curl -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/vnfs
```
```sh
curl -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/packages
```
```sh
curl -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/slas/template-descriptors
```
```sh
curl -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/tests
```
```sh
curl -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/nsts
```
```sh
curl -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/policies
```
The `Content-Type` header defines the format of the returned response. This header can be configured also as `"Content-type:application/json"`. In order to receive a certain descriptor by its ID, you can use

```sh
curl -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/network-services/{id}
```
```sh
curl -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/vnfs/{id}
```
```sh
curl -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/packages/{id}
```
```sh
curl -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/slas/template-descriptors/{id}
```
```sh
curl -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/tests/{id}
```
```sh
curl -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/nsts/{id}
```
```sh
curl -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/policies/{id}
```

where {id} is the 128-bit universally unique identifier (UUID) number that is attached to the descriptor from the 5GTANGO Catalogue and returned as a response as soon as it is uploaded.


### Method PUT

To update a descriptor is similar to the POST method, but it is required that a older version of the descriptor is stored in the Catalogues.

```sh
curl -X PUT --data-binary @nsd_example.yml -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/network-services
```
```sh
curl -X PUT --data-binary @vnfd_example.yml -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/vnfs
```
```sh
curl -X PUT --data-binary @pd_example.yml -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/packages
```
```sh
curl -X PUT --data-binary @sla-template-example.yml -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/slas/template-descriptors
```
```sh
curl -X PUT --data-binary @test-descrtiptor-example.yml -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/tests
```
```sh
curl -X PUT --data-binary @slice-template-example.yml.yml -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/nsts
```
```sh
curl -X PUT --data-binary @pld_example.yml -H "Content-type:application/x-yaml" http://localhost:4011/api/catalogues/v2/policies
```

### Method DELETE

To remove a descriptor by its ID

```sh
curl -X DELETE http://localhost:4011/api/catalogues/v2/network-services/{id}
```
```sh
curl -X DELETE http://localhost:4011/api/catalogues/v2/vnfs/{id}
```
```sh
curl -X DELETE http://localhost:4011/api/catalogues/v2/packages/{id}
```
```sh
curl -X DELETE http://localhost:4011/api/catalogues/v2/slas/template-descriptors/{id}
```
```sh
curl -X DELETE http://localhost:4011/api/catalogues/v2/tests/{id}
```
```sh
curl -X DELETE http://localhost:4011/api/catalogues/v2/nsts/{id}
```
```sh
curl -X DELETE http://localhost:4011/api/catalogues/v2/policies/{id}
```

## Packages/Arbitrary Files ##

The API for 5GTANGO packages (tgo-package) and arbitrary files works very similar to the API for the descriptors. Packages are compressed files, hosting several individual entities, some of which are descriptors, arbitrary files, etc. In order to support the storage of this kind of files, additional endpoints are provided.

## Method POST

In order to upload a package file or an arbitrary file, you can use

```sh
curl -X POST -H "Content-Type: application/zip" -H "Content-Disposition: attachment; filename=5gtango-test-package.tgo" --data-binary @5gtango-test-package.tgo  http://localhost:4011/api/catalogues/v2/tgo-packages
```
```sh
curl -X POST -H "Content-Type: application/octet-stream" -H "Content-Disposition: attachment; filename=MyExample.cfg" --data-binary @MyExample.cfg  http://localhost:4011/api/catalogues/v2/files
```

Header 'Content-Type' must be set to 'application/zip' for tgo-packages and `application/octet-stream` for files. Also, the HTTP header 'Content-Disposition' must be set to 'attachment; filename=```name_of_the_package/file```'

## Method GET

To receive a list of stored packages or files

```sh
curl -H "Content-Type: application/x-yaml" http://localhost:4011/api/catalogues/v2/tgo-packages
```
```sh
curl -H "Content-Type: application/x-yaml" http://localhost:4011/api/catalogues/v2/files
```
Same as above, the header `Content-Type` defines the format of the response and can be configured also as `application/json`. To receive the raw data response of a package/arbitrary file, you can use 

```sh
curl -H "Content-Type:application/zip" http://localhost:4011/api/catalogues/v2/tgo-packages/{id}
```
```sh
curl -H "Content-Type:application/octet-stream" http://localhost:4011/api/catalogues/v2/files/{id}
```
where `{id}` is the uuid attached to the package when it is uploaded. Yet, in order to receive only the metadata of the package/arbitrary file, the header `Content-Type` should be configured as `application/json` or `application/x-yaml` as

```sh
curl -H "Content-Type:application/x-yaml" http://localhost:4011/api/catalogues/v2/tgo-packages/{id}
```
```sh
curl -H "Content-Type:application/x-yaml" http://localhost:4011/api/catalogues/v2/files/{id}
```

## Method DELETE

To remove a package file by its ID

```sh
curl -X DELETE http://localhost:4011/api/catalogues/v2/tgo-packages/{id}
```

The same approach is followed for the upload of arbitrary files
```sh
curl -X DELETE http://localhost:4011/api/catalogues/v2/files/{id}
```

## Attaching mapping files to a package file ##
In order to associate the package with its content, it needs the provision of  a file including the {name, vendor, version} trios of the Package, VNF and NS descriptors along with the {file_uuid, file_name} pair of every arbitrary file in the package.
The validity of the mapping file is done by examining the existence of every entity mentioned inside. In order to send this type of file:
```
curl -X POST -H "Content-Type: application/json" --data-binary @package_mapping_file.json  http://localhost:4011/api/catalogues/v2/tgo-packages/mappings
```