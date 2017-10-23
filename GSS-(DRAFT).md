English | [简体中文](GSS-(DRAFT)-Chinese)

GSS, which is short for **General Storage Service**, designed for applications to use multiple cloud storage engine in single API, switching one to another without worrying about different SDK boundaries. GSS is first developed for our internal system, bridging several deployments of one applications for different customer, who requied to use different cloud storage engine, even in the same application. We want to share it for the internet as someone would come accross the same problem, finally we can control storage engines in one kick.

## Table of Contents

* [Vocabulary](#vocabulary)
* [Feature Needed](#feature-needed)
* [Definations](#definations)
* [Server Infrastructure](#server-infrastructure)
* [Software Implementation](#software-implementation)
* [Features](#features)
  * [Subscription Service](#subscription-service)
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

本部分描述 GSS RESTful API

### Protocol

GSS 使用 RESTful API 提供服务

```
[POST|PUT|GET|DELETE|OPTIONS] https://<gss-server>/api/<module>/<path>?e=<timestamp>&token=<token>
```

`OPTIONS` 请求将根据 ACL 返回可以使用何种 [HTTP动词](http://www.restapitutorial.com/lessons/httpmethods.html)

### API Function List

以下文档 URL 路径以 `/api` 之后为例展示，并且省略url参数 e, token

#### Provider 相关操作

##### GET /providers

获取可用的 provider 列表

##### POST /providers

新增 provider 实例

##### PUT /providers/:providerId

更新 provider

##### DELETE /providers/:providerId

删除 provider

#### Namespace 相关操作

##### GET /namespaces

获取可用 namespace 列表

##### POST /namespaces

创建 namespace 

##### PUT /namespaces/:namespaceId

更新 namespace 

##### DELETE /namespaces/:namespaceId

删除 namespace 

##### GET /namespaces/:namespaceId/snapshots

获取可用 namespace snapshot 列表

##### POST /namespaces/:namespaceId/snapshots

创建 namespace snapshot 项目

##### POST /namespaces/:namespaceId/snapshots/:snapshortId/restore

从 namespace snapshot 还原全部文件，该操作将自动创建一个新的 snapshot

##### DELETE /namespaces/:namespaceId/snapshots/:snapshortId

删除 namespace snapshot

#### Clients 相关操作

##### GET /clients

获取可用 client 列表

##### POST /clients

创建 client 

##### PUT /clients/:clientId

更新 client 

##### `DELETE /clients/:clientId`

删除 client 

#### ACL操作

##### GET /clients/:clientId/acl

获取 client 权限列表

##### GET /clients/:clientId/acl/:namespace/:fileId?

获取 client 对应 namespace（或其中某个文件）的权限

##### PUT /clients/:clientId/acl/:namespace/:fileId?

设置 client 对应 namespace（或其中某个文件）的权限

*INPUT:*

```javascript
{
  <auth-key>: <bool>,
}
// or
[<auth-key>...]
```

请参考 [gss.clients.acl](#collection-gssclientsacl)

##### DELETE /clients/:clientId/acl/:namespace/:fileId?

删除 client 对应 namespace（或其中某个文件）的全部权限

##### GET /namespace/:namespace/acl

获取 namespace 对应各 client 的权限列表

#### 文件操作

##### POST /files/:namespace/

上传文件

##### GET /files/:namespace/:fileId

获取文件

RESPONSE: bin data 

##### GET /files/:namespace/:fileId/schema

获取文件元信息

*RESPONSE:* JSON

##### GET /files/:namespace/:fileId/link

获取文件访问地址

RESPONSE: URL

##### GET /files/:namespace/:fileId/link?type=download&filename=<filename>

获取文件下载地址

RESPONSE: URL

##### DELETE /files/:namespace/:fileId

删除文件

##### DELETE /files/:namespace/:fileId

删除文件

##### POST /files/:namespace/:fileId/transform/:type

文档格式转换

#### Additional Commands

##### POST /command/cp

跨 namespace 复制文件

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

跨 namespace 移动文件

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

镜像 namespace，若 namespace2 中 已存在文件，则在操作前创建快照

##### POST /command/archive/:namespace

执行批量备份操作

*INPUT:*

```javascript
{
  files: [<fileId>...],
  path: <string>,        // Optional
  callback: <string>     // Optional
}
```

##### POST /command/archive/:namespace/restore

执行批量恢复操作

*INPUT(multipart/form-data):*

```javascript
{
  path: <string>,        // Optional
  archive: <file>,
}
```

支持 `.tar.gz`, `.zip`, `.rar`

#### 订阅服务

##### GET /notification

获取当前订阅消息

##### POST /notification/subscribe

订阅消息

##### POST /notification/unsubscribe

取消订阅

...

## Database Design

GSS 使用 Mongodb 作为主要数据库，并可使用 Redis 作为缓存服务

### 数据词典

#### Collection `gss.namespaces`

存储服务命名空间，用来服务不同应用模块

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

存储CSP配置，可关联至多个命名空间

```javascript
{
  _id: <ObjectId>,
  type: <string>,          // 对应CSS提供商所列举的
  name: <string>,
  authInfo: {
    accessKey: <string>,
    acesssSecret: <string>,
    …                      // 对应不同CSS提供商的安全访问参数
  },
  buckets: <string array>, // 列举可用的bucket
  dateExpire: <timestamp>,
}
```

#### Collection `gss.files`

存储文件信息，设计参照了[GridFS](https://docs.mongodb.com/manual/core/gridfs/#the-files-collection)

```javascript
{
  _id: <ObjectId>,
  fileId: <uuid>,
  version: <num>,
  isCurrent: <bool>,
  namespace: <string>,
  length: <num>,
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

#### Collection `gss.snapshots`

文件快照

{
  _id: <ObjectId>,
  namespace: <string>,
  dateCreate: <timestamp>,
}

#### Collection `gss.snapshots.files`

文件快照

{
  _id: <ObjectId>,
  snapshotId: <ObjectId>,
  <filefields...>,
}

#### Collection `gss.clients`

应用配置

```javascript
{
  _id: <ObjectId>,
  clientId: <string>,
  clientKey: <string>,
  clientSecret: <string>,
  name: <string>,            // Optional
  description: <string>,     // Optional
  callbackUrl: <string>,
  namespaces: [<string>...],
}
```

`clientKey`,  `clientSecret` 用于验证 client 身份

#### Collection `gss.clients.acl`

应用权限配置

```javascript
{
  _id: <ObjectId>,
  clientId: <ObjectId>,
  fileId: <ObjectId>,           // Optional
  namespace: <string>,          // (1)
  access: [<string:enums>...]   // (2)
}
```

*(1)* 命名空间可使用通配符`*`, `*.abc`

*(2)* 不同关键字对应的操作：

| Key | Action | Description|
|----:|--------|------------|
| M | Manage | 修改元信息、设置当前版本等操作 |
| G | Get | 获取文件 |
| A | Add | 上传文件（仅针对 namespace）|
| U | Update | 上传文件（创建新版本版本）|
| D | Delete | 删除文件 |
| B | Backup | 批量备份（仅针对 namespace） |
| R | Restore | 批量还原（仅针对 namespace）|

#### Collection `gss.urlcache`

存储provider访问、下载链接，可使用Redis替代

```javascript
{
  _id: <ObjectId>,
  namespace: <string>,
  fileId: <uuid>, //uniq indexed
  url: <string>,
  dateExpires: <timestamp>,
}
```

