# MinIO Lustre 文件系统优化方案

## 优化目标
减少 MinIO 在 Lustre 文件系统上进行对象上传时的跨目录 rename 操作，提升性能。

## 修改内容

### 1. 临时目录命名和位置优化
- **原逻辑**：临时对象创建在专用的 `minioMetaTmpBucket` 中
- **新逻辑**：临时对象创建在最终对象的同级目录中，使用 `.minio-tmp.{uuid}` 前缀

### 2. 具体修改点

#### A. 临时对象路径生成
```go
// 原代码
uniqueID := mustGetUUID()
tempObj := uniqueID

// 新代码  
uniqueID := mustGetUUID()
var tempObj string
objectDir := path.Dir(object)
if objectDir == "." {
    // Object is in bucket root
    tempObj = ".minio-tmp." + uniqueID
} else {
    // Object is in a subdirectory
    tempObj = pathJoin(objectDir, ".minio-tmp."+uniqueID)
}
```

#### B. 临时对象存储位置
```go
// 原代码
defer er.deleteAll(context.Background(), minioMetaTmpBucket, tempObj)

// 新代码
defer er.deleteAll(context.Background(), bucket, tempObj)
```

#### C. 写入器bucket指定
```go
// 原代码
writers[i] = newBitrotWriter(disk, bucket, minioMetaTmpBucket, tempErasureObj, ...)

// 新代码
writers[i] = newBitrotWriter(disk, bucket, bucket, tempErasureObj, ...)
```

#### D. renameData 调用
```go
// 原代码
onlineDisks, versions, oldDataDir, err := renameData(ctx, onlineDisks, minioMetaTmpBucket, tempObj, ...)

// 新代码
onlineDisks, versions, oldDataDir, err := renameData(ctx, onlineDisks, bucket, tempObj, ...)
```

## 优化效果

### 优化前的流程
1. 在 `minioMetaTmpBucket` 中创建临时对象目录
2. 写入数据到临时目录
3. 跨bucket将整个临时目录 rename 到目标bucket
4. 可能涉及跨 MDT 的昂贵操作

### 优化后的流程
1. 在目标对象的同级目录创建 `.minio-tmp.{uuid}` 临时目录
2. 写入数据到临时目录
3. 在同一父目录内进行 rename 操作（临时目录 → 最终目录）
4. 避免跨 MDT 操作，大幅提升性能

## 示例

假设要上传对象到 `/bucket/dir1/dir2/object`：

- **优化前**：
  - 临时目录：`/tmp-bucket/{uuid}/`
  - 最终目录：`/bucket/dir1/dir2/object/`
  - 需要跨 bucket 的 rename

- **优化后**：
  - 临时目录：`/bucket/dir1/dir2/.minio-tmp.{uuid}/`
  - 最终目录：`/bucket/dir1/dir2/object/`
  - 只需同级目录内的 rename

## 兼容性
此修改保持与现有 MinIO API 的完全兼容，只是优化了内部的文件系统操作流程。
