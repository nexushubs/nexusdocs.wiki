## 简介

General Storage Service (GSS)，通用存储服务目的在于实现一个可使用多个存储源、进行统一管理的文件存储服务，解决客户需要不同存储源存放私有文件的需求，并最终可演化为通用的存储服务，使应用项目无需关注具体文件存储的复杂操作，而使用统一接口操作。

## 需求

* 提供文件存储的上传、下载、访问（下载和访问操作可重定向到资源提供者）、检索、删除等基本操作；
* 提供文件的历史版本存储管理（待定）；
* 同一个应用使用命名空间管理不同类型的存储仓库实例，每个命名空间可独立配置云存储参数；
* 文件应用端统一上传，再根据配置分发至相应云存储空间；
* 客户端请求资源时，由GSI处理权限审查及生成安全链接；

## 名词词典

| Word | Explanation |
|------|-------------|
| GSS | 通用存储接口（本服务） |
| CSP, Provider | Cloud Storage Provider文件存储服务提供商，简称Provider |
| namespace | 存储资源命名空间，在应用中不同用途使用不同的Provider及其子资源（bucket） |
| bucket | Provider服务的仓库，若该Provider不提供仓库，则默认为`default` |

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

* Gateway层，校验client权限，处理请求参数分发到个模块；
* Process层
  * `Fileinfo`模块，对数据进行预处理，计算md5 hash，获取图片元数据等，并将文件存储于本地；
  * `Manage`模块，负责管理namespace，providers，clients；
  * `Operation`模块，文件版本管理，检索，备份，还原等操作，拟定支持cli；
* Proxy层，使用各个Provider对应的驱动，链接CSP服务，进行相关操作；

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


## API文档

### 接口样式

GSS使用RESTful API提供服务

```
[POST|PUT|GET|DELETE] https://<gss-server>/api/<module>/<path>?e=<timestamp>&token=<token>
```

以下文档URL路径以`/api`之后为例展示，并且省略url参数e、token

### API列表

#### > GET /namespaces

#### > POST /files/:namespace

上传文件

#### > DELETE /files/:namespace/:fileId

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

