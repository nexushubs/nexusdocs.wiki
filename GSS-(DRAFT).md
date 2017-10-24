English | [简体中文](GSS-(DRAFT)-Chinese)

<img src="https://cube-site.oss-cn-beijing.aliyuncs.com/wiki/gss-logo.svg" alt="gss-logo" width="128">

GSS, which is short for **General Storage Service**, is designed for applications to use multiple cloud storage engine in single API, switching one to another without worrying about different SDK boundaries. GSS is first developed for our internal system, bridging several deployments of one applications for different customers, who requied to use different cloud storage engine, even in the same application. We want to share it for the internet as someone would come accross the same problem, finally we can control storage engines in one kick.

## Table of Contents

* [Vocabulary](#vocabulary)
* [Feature Needed](#feature-needed)
* [Definations](#definations)
* [Server Infrastructure](#server-infrastructure)
* [Software Implementation](#software-implementation)
* [Features](#features)
  * [Subscription Service](#subscription-service)
  * [Directory Browsing](#directory-browsing)
  * [Access Control List(ACL)](#access-control-list-acl)
  * [Snapshots](#snapshots)
  * [Cross Namespace Operations](#cross-namespace-operations)
  * [CSP Supporting List](#csp-supporting-list)
* [API](#API)
  * [Protocol](#Protocol)
  * [API Function List](#api-function-list)
* [Database Design](#database-design)

## Vocabulary

| Word | Explanation |
|------|-------------|
| GSS | General Storage Service (this software) |
| CSP, provider | Cloud Storage Provider, as existing PAAS file/object storage engine, see [Supported Providers](#csp-supporting-list) |
| Client | The application using GSS API |
| Bucket | The as called storage unit for most storage engine |
| Namespace | The separation unit, used to store a bunch of files in the specified provider & bucket |
| File | Binary file data, and its extra meta information |

## Features Needed

* File storage
  * Providing uploading, downloading, viewing, searching, deletion operation of file (downloading and viewing will be redirected to provider URI).
  * Stores file history versions (to be done in latest future).
  * Managing different type of files by namespaces, each namespace can be associated to its own provider and bucket.
  * File is uploading to GSS, and then to the specified provider storage.
  * When client is requesting an resource for, GSS checks authority, and then redirecting to safe URI.
  * Batch upload, download (supporting .zip, .rar, .tar.gz).
  * Creating and snapshot and later restore from it, need not worry about data loss.
  * Copying and moving files between different namespaces.
* File Format Utilities
  * Providing useful file format conveting service, e.g. .doc to .pdf；
  * Extracting attachment from a email body, useful for auto file receiving feature.

## Definations

### Client

A client is defined as the application using GSS service. 

When a client is visiting GSS API, identifications must be provided, GSS checks with configured ACL, and limit validates whether the operation is legal.

Client identify itself by `clientKey`, and provides `clientSecret` for further authority check.

### Namespace

GSS Namespace consists of possitive ordered (deeper to the right) space names, separated by `.`, each level of name describes logical usage of files, only lower case letters can be used. Examples:

```
document.private, user.files, avatar
```

Wildcard `*` (asterisk) can be used as the rightmost part in a namespace, for more than one namespace share the same higher levels, and it should be used only once. For example, `user.*` may includes `user.avatar` and `user.image`. Please notice that namespace with wildcard has lower priority to the ones have none.

A namespace can be associated to one bucket of a provider.

Namespaces begins with `gss.` are reserved keywords, which are used for internal references.

| Special Namespace | Description |
| --------- | ----------- |
| `gss.namespaces` | Exsisting namespace |
| `gss.clients` | Client instances in the server |
| `gss.providers` | Configured providers |

### URI

File objects can be represented by URI in GSS and clients, as the following format:

```
gss://<gss-server>/<namespace>/[path]/<file.fileId>.<file.extension>[?ver=<file.version>]
```

(`ver` is optional, if `isCurrent` field is not set)

Or as javascript object:

```javascript
{
  namespace: <string>,
  fileId: <ObjectId>,
  path: <string>       // Optional
  ver: <num>,          // Optional
}
```

## Server Infrastructure

* `Gateway` module, checking authorities, proccessing parameters and forward request to the right module.
* `Processer` module, file data processing, format transform etc.
  * `Manager` module, managing namespaces, providers, clients, acl.
  * `FileInfo` module, hashing file for md5, fetch meta information of images, save file in local file system.
  * `Transformer` module, file format transform，e.g. `.doc` to `.pdf`,
  * `Parser` module，parsing email body and extract attachment as files.
  * `Commander` module, archive backup, restore, copy along different namespaces.
* `Proxy` module, using provider SDK and forward operations to provider APIs.
* `TaskRunner` module，providing task queue service for each module, and send notifications to clients subscribed to the operation.

Resource request routing diagram:

<img src="https://cube-site.oss-cn-beijing.aliyuncs.com/wiki/gss-namespace-routing.svg" alt="gss-routing">

## Software Implementation

The software contains the following parts:

* A API service running on internet (or the network visible for the client) as main service, respond to client requests.
* A cli tool running on GSS server, for easier maintinance operations.
* A javascript SDK, for friendly development process.

## Features

### Subscription Service

Subscription service is used for result notification of long time operations, or operations from another client which he wants to know about.

**Global Subscription**：

Before using subscripton service, a client need to configure callback URL, and whether to be notified by its own operations.

**One Time Subscription**：

Callback URL can be provided for result notification when a client requests for a long time operation, the callback URL will overwrite global setting.

**Subscription Types**：

| Operation Type | Description |
| ----------------- | ----------- |
| `file-operation` | File upload, download, viewing |
| `file-transform` | File transform result (when using async request) |
| `file-command` | File archive, copy, snapshot, restore |
| `email-attatchment` | Email attachment parsing |

### Directory Browsing

When a file is uploaded, directory structure is automatically generated by `path` field, you can also memually create a sub directory if neccessary.

| Operation | Description |
| --------- | ----------- |
| List      | List sub-directories and files in the directory |
| Delete    | Delete all sub-directories and files in current directory and subs |

See: [API: Directory Operations](#directory-operations), [DB: gss.dirs](#collection-gssdirs)

### Access Control List (ACL)

ACL describes which operation could be done when a client visiting namespace or file.

The final ACL policy:

* Follows "authorized as configured" principle, a client has right to visit the file only if the system allows it to do so.
* Priorities: namespace with wildcard ← namespace specified ← file specified.

See：[API: ACL Operations](#acl-operations), [DB Collection gss.clients.acl](#collection-gssclientsacl)

### Snapshots

Take a snapshot for a namespace, so all the file informations is saved, the snapshot can be restored later if needed.

A snapshot is automatically taken before a restore operation, to avoid data loss.

A snapshot can be downloaded as archive.

### Cross Namespace Operations

Cross namespace operationg allows copy, move, or even totally mirror between different namespaces.

See：[API: Additional Commands](#additional-commands): `/command/cp`, `/command/mv`, `/command/mirror`.

### CSP Supporting List

| Name | Description | SDK |
|------|-------------|-----|
| AliOSS | Aliyun OSS | https://github.com/ali-sdk/ali-oss |
| CubeFS | A MongoDB GridFS based file system | @nexushubs/cube |
| AmazonS3 | Amazon S3 object storage | https://github.com/aws/aws-sdk-js |
| Qiniu | Qiniu Cloud storage | https://github.com/qiniu/nodejs-sdk |
| GSSForward | Proxy to another GSS server |  |
| ... | ... | ... |

## API

GSS uses RESTful style API.

### Protocol

API url string:

```
[POST|PUT|GET|DELETE|OPTIONS] https://<gss-server>/api/<module>/<path>?e=<timestamp>&token=<token>
```

`OPTIONS` request will get which [HTTP verb](http://www.restapitutorial.com/lessons/httpmethods.html) can be used to specified resource or operation.

### API Function List

The following documentation will use URI path after `/api` for short, and ignore URL query parameter `e` and `token`.

* [Provider Operations](#provider-operations)
  * [GET /providers](#get-providers)
  * [POST /providers](#post-providers)
  * [PUT /providers/:providerId](#put-providersproviderid)
  * [DELETE /providers/:providerId](#delete-providersproviderid)
* [Namespace Operations](#namespace-operations)
  * [GET /namespaces](#get-namespaces)
  * [POST /namespaces](#post-namespaces)
  * [PUT /namespaces/:namespaceId](#put-namespacesnamespaceId)
  * [DELETE /namespaces/:namespaceId](#delete-namespacesnamespaceid)
  * [GET /namespaces/:namespaceId/snapshots](#get-namespacesnamespaceidsnapshots)
  * [POST /namespaces/:namespaceId/snapshots](#post-namespacesnamespaceidsnapshots)
  * [GET /namespaces/:namespaceId/snapshots/:snapshotId](#get-namespacesnamespaceidsnapshotssnapshotid)
  * [GET /namespaces/:namespaceId/snapshots/:snapshotId/files](#get-namespacesnamespaceidsnapshotssnapshotidfiles)
  * [POST /namespaces/:namespaceId/snapshots/:snapshotId/restore](#post-namespacesnamespaceidsnapshotssnapshotidrestore)
  * [DELETE /namespaces/:namespaceId/snapshots/:snapshotId](#delete-namespacesnamespaceidsnapshotssnapshotid)
* [Clients Operations](#clients-operations)
  * [GET /clients](#get-clients)
  * [POST /clients](#post-clients)
  * [PUT /clients/:clientId](#put-clientsclientid)
  * [DELETE /clients/:clientId](##delete-clientsclientid)
* [ACL Operations](#acl-operations)
  * [GET /clients/:clientId/acl](#get-clientsclientidacl)
  * [GET /clients/:clientId/acl/:namespace/:fileId?](#get-clientsclientidaclnamespacefileid)
  * [PUT /clients/:clientId/acl/:namespace/:fileId?](#put-clientsclientidaclnamespacefileid)
  * [DELETE /clients/:clientId/acl/:namespace/:fileId?](#delete-clientsclientidaclnamespacefileid)
  * [GET /namespace/:namespace/acl](#get-namespacenamespaceacl)
* [Directory Operations](#directory-operations)
  * [GET /dir/:path](#get-dirpath)
  * [POST /dir/:path](#post-dirpath)
  * [DELETE /dir/:path](#delete-dirpath)
* [File Operation](#file-operation)
  * [POST /files/:namespace/](#post-filesnamespace)
  * [GET /files/:namespace/:fileId[/download[:filename]]](#get-filesnamespacefileiddownloadfilename)
  * [GET /files/:namespace/:fileId/meta](#get-filesnamespacefileid/meta)
  * [GET /files/:namespace/:fileId/link[/download[:filename]]](#get-filesnamespacefileidlinkdownloadfilename)
  * [DELETE /files/:namespace/:fileId](#delete-filesnamespacefileid)
  * [POST /files/:namespace/:fileId/transform/:type](#post-filesnamespacefileidtransformtype)
* [Additional Commands](#additional-commands)
  * [POST /command/cp](#post-command/cp)
  * [POST /command/mv](#post-command/mv)
  * [POST /command/mirror/:namespace1/:namespace2](#post-commandmirrornamespace1namespace2)
  * [POST /command/archive/:namespace](#post-commandarchivenamespace)
  * [POST /command/archive/:namespace/restore](#post-commandarchivenamespace/restore)
* [Subscription Service](#subscription-service)
  * [GET /notification](#get-notification)
  * [POST /notification/subscribe](#post-notificationsubscribe)
  * [POST /notification/unsubscribe](#post-notificationunsubscribe)

#### Provider Operations

##### GET /providers

Fetch all available providers.

##### POST /providers

Add new provider instance.

##### PUT /providers/:providerId

Update existing provider.

##### DELETE /providers/:providerId

Delete provider instance.

#### Namespace Operations

##### GET /namespaces

Fetch all namespaces.

##### POST /namespaces

Add new namespace.

##### PUT /namespaces/:namespaceId

Update exsisting namespace.

##### DELETE /namespaces/:namespaceId

Delete namespace.

##### GET /namespaces/:namespaceId/snapshots

Get all snapshots for current namespace.

##### POST /namespaces/:namespaceId/snapshots

Create new snapshot for current namespace.

##### GET /namespaces/:namespaceId/snapshots/:snapshotId

Get snapshot information.

##### GET /namespaces/:namespaceId/snapshots/:snapshotId/files

Get snapshot file list.

##### POST /namespaces/:namespaceId/snapshots/:snapshotId/restore

Restore namspace from a snapshot, this operation will automatically create a new snapshot just before it starts.

##### DELETE /namespaces/:namespaceId/snapshots/:snapshotId

Delete namespace snapshot.

#### Clients Operations

##### GET /clients

Get all clients.

##### POST /clients

Create new client.

##### PUT /clients/:clientId

Update exsiting client.

##### `DELETE /clients/:clientId`

Delete client.

#### ACL Operations

##### GET /clients/:clientId/acl

Get ACL for client.

##### GET /clients/:clientId/acl/:namespace/:fileId?

Get ACL for client using spesified namespace or file.

##### PUT /clients/:clientId/acl/:namespace/:fileId?

Set ACL for namespace or file.

*INPUT:*

```javascript
{
  <auth-key>: <bool>,
}
// or
[<auth-key>...]
```

See [gss.clients.acl](#collection-gssclientsacl)

##### DELETE /clients/:clientId/acl/:namespace/:fileId?

Remove all ACL strategy for specified namsepace or file.

##### GET /namespace/:namespace/acl

Get ACL of all clients of specified namespace

#### Directory Operations

##### GET /dir/:path

Get sub dirs & files in current dir. when path is missing, root directory is returned.

*OUTPUT:*

```javascript
{
  dirs: [<string>...],
  files: [{
    fileId: <ObjectId>,
    name: <string>,
    contentType: <string>,
    size: <num>,
  }...],
}
```

##### POST /dir/:path

Create new sub dir in current dir

*INPUT:*

```javascript
{
  name: <string>,
}
```

##### DELETE /dir/:path

Remove all sub dirs and files in a dir.

#### File Operation

##### POST /files/:namespace/

Upload a new file

##### GET /files/:namespace/:fileId

Fetch a file

##### GET /files/:namespace/:fileId[/download[/:filename]]

Fetch a file for viewing or downloading.

*RESPONSE:* bin data 

##### GET /files/:namespace/:fileId/meta

Fetch file meta information.

*RESPONSE:* JSON

##### GET /files/:namespace/:fileId/link[/download[/:filename]]

Get file secure link for viewing or downloading from provider.

*RESPONSE:* URL

##### DELETE /files/:namespace/:fileId

Delete a file

##### POST /files/:namespace/:fileId/transform/:type

File format convertion

#### Additional Commands

##### POST /command/cp

Copy files accross namespaces

*INPUT:*

```javascript
{
  source: {
    namespace: <string>,
    files: [<ObjectId>...],
  },
  dist: {
    namespace: <string>,
    path: <string>,         // Optional
  }
  callback: <string>     // Optional
}
```

##### POST /command/mv

Move files accross namespaces

*INPUT:*

```javascript
{
  source: {
    namespace: <string>,
    files: [<ObjectId>...],
  },
  dist: {
    namespace: <string>,
    path: <string>,         // Optional
  }
  callback: <string>     // Optional
}
```

##### POST /command/mirror/:namespace1/:namespace2

Copy all files from namespace1 to namespace2.

**CAUTION:** this operation will clean up all files in namespace2, before that it will automatically create a snapshot if any file exists.

##### POST /command/archive/:namespace

Archive files, and then create downloadable package for later downloading.

*INPUT:*

```javascript
{
  files: [<fileId>...],
  path: <string>,        // Optional
  callback: <string>     // Optional
}
```
Support `.tar.gz`, `.zip`, `.rar` format.

##### POST /command/archive/:namespace/restore

Restore from a archive file.

*INPUT(multipart/form-data):*

```javascript
{
  path: <string>,        // Optional
  archive: <file>,
}
```

#### Subscription Service

##### GET /notification

Get current subscriptions.

##### POST /notification/subscribe

Subscribe to a new operation.

##### POST /notification/unsubscribe

Unsubscribe to an operation.

...

## Database Design

GSS uses Mongodb as main database, and Redis for cache.

### Database Collections

* [gss.namespaces](#collection-gssnamespaces)
* [gss.providers](#collection-gssproviders)
* [gss.files](#collection-gssfiles)
* [gss.dirs](#collection-gssdirs)
* [gss.snapshots](#collection-gsssnapshots)
* [gss.snapshots.files](#collection-gsssnapshotsfiles)
* [gss.clients](#collection-gssclients)
* [gss.clients.acl](#collection-gssclientsacl)
* [gss.urlcache](#collection-gssurlcache)

#### Collection `gss.namespaces`

Stores namespaces.

```javascript
{
  _id: <ObjectId>,
  name: <string>,
  description: <string>,
  providerId: <ObjectId>,
  bucket: <string>,
}
```

#### Collection `gss.providers`

Stores providers.

```javascript
{
  _id: <ObjectId>,
  type: <string>,          // See [CSP Supporting List](#csp-supporting-list)
  name: <string>,
  authInfo: {
    accessKey: <string>,
    acesssSecret: <string>,
    …                      // CSP specified parameters
  },
  buckets: <string array>, // Exsisting bucket list
  dateExpire: <timestamp>,
}
```

#### Collection `gss.files`

Stores file objects, somes of the fields are refered to [GridFS](https://docs.mongodb.com/manual/core/gridfs/#the-files-collection)

```javascript
{
  _id: <ObjectId>,
  fileId: <uuid>,
  version: <num>,
  isCurrent: <bool>,
  namespace: <string>,
  size: <num>,
  uploadDate: <timestamp>,
  md5: <hash>,
  path: <string>,
  filename: <string>,
  contentType: <string>,
  aliases: [<string>...],
  isDelete: <bool>,
  metadata: <any>,
}
```

#### Collection `gss.dirs`

Stores virtual path information.

```javascript
{
  _id: <ObjectId>,
  namespace: <string>,
  path: <string>,
  name: <string>,
}
```

#### Collection `gss.snapshots`

Snapshots

{
  _id: <ObjectId>,
  namespace: <string>,
  dateCreate: <timestamp>,
}

#### Collection `gss.snapshots.files`

Snapshot files, one document for a file.

{
  _id: <ObjectId>,
  snapshotId: <ObjectId>,
  <filefields...>,
}

#### Collection `gss.clients`

Stores clients.

```javascript
{
  _id: <ObjectId>,
  clientId: <string>,
  clientKey: <string>,
  clientSecret: <string>,
  name: <string>,            // Optional
  description: <string>,     // Optional
  callbackUrl: <string>,
}
```

`clientKey`,  `clientSecret` 用于验证 client 身份

#### Collection `gss.clients.acl`

Stores client acl for specified namespace or file.

```javascript
{
  _id: <ObjectId>,
  clientId: <ObjectId>,
  fileId: <ObjectId>,           // Optional
  namespace: <string>,          // (1)
  access: [<string:enums>...]   // (2)
}
```

*References:*

1. Wildcard are can be used, like `*`, `*.abc`.
2. Operation keys:

| Key | Action | Description|
|----:|--------|------------|
| M | Manage | Manage file meta information, set current version |
| G | Get | Fetch a file |
| A | Add | Upload a file（only for namespace) |
| U | Update | Upload a new version for a file, or replace existing one |
| D | Delete | Remove a name |
| B | Backup | Archive (only for namespace)  |
| R | Restore | Restore from a archive (only for namespace) |

#### Collection `gss.urlcache`

Stores temperary file links for viewing and downloading, can be used in Redis

```javascript
{
  _id: <ObjectId>,
  namespace: <string>,
  fileId: <uuid>, //uniq indexed
  url: <string>,
  dateExpires: <timestamp>,
}
```

