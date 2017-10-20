## 简介

General Storage Service (GSS)，通用存储服务，该项目的目的在于实现一个可使用多个存储源、进行统一管理的文件存储服务，解决客户需要不同存储源存放私有文件的需求。GSS最终可演化为通用的存储服务，使应用项目无需关注具体文件存储服务的访问实现，而使用统一接口进行操作。

## 名词词典

| Word | Explanation |
|------|-------------|
| GSS | 通用存储接口（本服务） |
| CSP, provider | Cloud Storage Provider文件存储服务提供商，简称provider |
| client | 使用GSS应用服务，这里作为GSS API的客户端 |
| namespace | 存储资源命名空间，在应用中不同用途使用不同的provider及其子资源（bucket） |
| bucket | provider服务的仓库，若该provider不提供仓库，则默认为`default` |

## 需求

* 文件存储
  * 提供文件存储的上传、下载、访问（下载和访问操作可重定向到provider）、检索、删除等基本操作；
  * 提供文件的历史版本存储管理（待定）；
  * 基于namespace管理不同类型的文件，每个命名空间可独立配置provider；
  * 文件统一上传至GSS，再根据配置分发至相应云存储空间；
  * 客户端请求资源时，由GSS审查权限，并生成指向provider的安全URL；
  * 批量上传、批量下载（zip，rar，gz）；
  * 为namespace创建、恢复snapshot，做到任意恢复；
  * 跨namespace操作，实现不同namespace之间文件的复制、移动操作；
* 格式转换
  * 提供文件格式转换服务，将文档转换为PDF、图片等；
  * 提供Email附件提取及保存服务；

## CSP支持列表

| Name | Description |
|------|-------------|
| AliOSS | 阿里云OSS服务 |
| CubeFS | 现有依赖MongoDB GridFS的文件存储方式 |
| AmazonS3 | Amazon云存储服务 |
| Qiniu | 七牛云 |
| ... | ... |

## 服务描述

### 服务分层

* `Gateway` 层，校验client权限，处理请求参数分发到个模块；
* `Process` 层，提供文件数据处理、数据格式转换相关操作
  * `Manage` 层，负责管理namespaces，providers，clients，files；
  * `FileInfo` 模块，对数据进行预处理，计算md5 hash，获取图片元数据等，并将文件存储于本地；
  * `Transform` 模块，对文档格式进行转换，如.doc转换.pdf；
  * `EmailParser` 模块，对email进行分析，提取其中的附件并存储；
* `Proxy` 层，使用各个Provider对应的驱动，链接CSP服务，进行相关操作；
* `Operation` 服务，文件版本管理，检索，备份，还原等操作，拟定支持cli；
* `Notification` 服务，提供已订阅的异步文档处理结果的通知服务；

### 服务实现

软件实现包含以下几部分

* 部署在网络上的API Service，为GSS的主要部分，用来响应client的请求；
* 一个可在GSS所在Server上运行的cli版本，满足快捷的运维需求；
* Javascript SDK，方便client访问GSS API；

### URI

文件资源在应用内部可使用URI来定位，格式如下：

```
gss://<server>/<namespace>/<file.fileId>.<file.extension>[?ver=<file.version>]
```
（其中ver参数为可选，若没有则指定isCurrent字段的版本）

或使用对象：

```javascript
{
  namespace: <string>,
  fileId: <ObjectId>,
  ver: <num>,  //可选
}
```

### 订阅服务

订阅服务用于耗时较长的异步操作（如文档转换）的结果通知，或者其他client的操作通知

**全局订阅**：

client在使用订阅服务之前，需要配置callback URL。全局订阅中，可设置该操作申请者者本身是否被通知；

**单条订阅**：

在单次操作中，可只订阅该操作的结果，并可配置独立的callback URL

**订阅类型**：

| Subscription Type | Description |
| ----------------- | ----------- |
| file-transform | 文档转换结果（当使用异步方式时） |
| file-operation | 文件操作（上传、修改、删除、访问） |
| email-attatchment | 邮件附件解析成功 |

## API文档

### 接口样式

GSS使用RESTful API提供服务

```
[POST|PUT|GET|DELETE] https://<gss-server>/api/<module>/<path>?e=<timestamp>&token=<token>
```

以下文档URL路径以`/api`之后为例展示，并且省略url参数e、token

### API列表

#### 基础数据操作

`GET /providers`

获取可用的CSP列表

`POST /providers`

新增provider实例

`PUT /providers/:providerId`

更新provider

`DELETE /providers/:providerId`

删除provider

`GET /namespaces`

获取可用命名空间列表

`POST /namespaces`

创建命名空间

`PUT /namespaces/:namespaceId`

更新命名空间

`DELETE /namespaces/:namespaceId`

删除命名空间

`POST /files/:namespace`

#### 文件操作

上传文件

`GET /files/:namespace/:fileId`

获取文件

RESPONSE: bin data 

`GET /files/:namespace/:fileId/schema`

获取文件元信息

RESPONSE: JSON

`GET /files/:namespace/:fileId/link`

获取文件访问地址

RESPONSE: URL

`GET /files/:namespace/:fileId/link?type=download&filename=<filename>`

获取文件下载地址

RESPONSE: URL

`DELETE /files/:namespace/:fileId`

删除文件

`DELETE /files/:namespace/:fileId`

删除文件

`POST /files/:namespace/:fileId/transform/:type`

文档格式转换

#### 订阅服务

`GET /notification`

获取当前订阅消息

`POST /notification/subscribe`

订阅消息

`POST /notification/unsubscribe`

取消订阅

...

## 数据库设计

GSS使用Mongodb作为主要数据库，并可使用Redis作为缓存服务

### 数据词典

#### > gss.namespaces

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

#### > gss.providers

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
  dateExpire: <ISODate>
}
```

#### > gss.files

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
  aliases: <string array>,
  metadata: <any>,
}
```

#### > gss.clients

存储CSP配置，可关联至多个命名空间

```javascript
{
  _id: <ObjectId>,
  clientId: <string>,
  secretKey: <string>,
  callbackUrl: <string>,
  rights: {    // 权限配置
    manageNamespace: <bool>,
    namespaces: {
      <some_namespace>: ['C', 'U', 'R', 'D'],
      ...,
    },
  },
}
```

#### > gss.urlcache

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

