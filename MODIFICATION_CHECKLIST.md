# MinIO Lustre 优化 - 完整修改清单

## 需要修改的文件

### 1. cmd/erasure-object.go ✅ (已修改)
- `putObject` 函数中的临时对象路径生成
- 写入器的 bucket 参数
- renameData 调用

### 2. cmd/erasure-multipart.go ❌ (需要修改)
**位置**: PutObjectPart 函数 (~600行)
```go
// 当前代码
tmpPart := fmt.Sprintf("%sx%d", mustGetUUID(), time.Now().UnixNano())
defer er.deleteAll(context.Background(), minioMetaTmpBucket, tmpPart)
writers[i] = newBitrotWriter(disk, bucket, minioMetaTmpBucket, tmpPartPath, ...)
onlineDisks, err = er.renamePart(ctx, onlineDisks, minioMetaTmpBucket, tmpPartPath, ...)

// 需要改为
uploadPath := pathJoin(bucket, object, uploadID)
parentDir := path.Dir(uploadPath)
tmpPart := pathJoin(parentDir, ".minio-tmp."+fmt.Sprintf("%sx%d", mustGetUUID(), time.Now().UnixNano()))
defer er.deleteAll(context.Background(), bucket, tmpPart)
writers[i] = newBitrotWriter(disk, bucket, bucket, tmpPartPath, ...)
onlineDisks, err = er.renamePart(ctx, onlineDisks, bucket, tmpPartPath, ...)
```

### 3. cmd/erasure-healing.go ❌ (需要修改)
**位置**: healObject 函数 (~650行)
```go
// 当前代码
defer er.deleteAll(context.Background(), minioMetaTmpBucket, tmpID)
if _, err = disk.RenameData(ctx, minioMetaTmpBucket, tmpID, partsMetadata[i], bucket, object, RenameOptions{}); err != nil {

// 需要改为
objectDir := path.Dir(object)
tmpID := pathJoin(objectDir, ".minio-tmp."+mustGetUUID())
defer er.deleteAll(context.Background(), bucket, tmpID)
if _, err = disk.RenameData(ctx, bucket, tmpID, partsMetadata[i], bucket, object, RenameOptions{}); err != nil {
```

### 4. cmd/xl-storage.go ❌ (可能需要修改)
**位置**: RenameData 函数中的清理逻辑
- 需要检查是否有特殊的 minioMetaTmpBucket 处理逻辑需要调整

### 5. cmd/prepare-storage.go ❌ (可能需要修改)
**位置**: 启动时的临时文件清理逻辑
- 目前清理 minioMetaTmpBucket，可能需要额外清理散布在各 bucket 中的 .minio-tmp.* 目录

### 6. cmd/erasure-server-pool.go ❌ (可能需要修改)
**位置**: 某些锁定逻辑
- 检查是否有基于 minioMetaTmpBucket 的锁定需要调整

## 修改复杂度分析

### 高优先级修改 (必须)
1. ✅ **erasure-object.go** - PutObject 流程
2. ❌ **erasure-multipart.go** - 多分片上传流程  
3. ❌ **erasure-healing.go** - 修复流程

### 中优先级修改 (建议)
4. ❌ **prepare-storage.go** - 启动清理逻辑
5. ❌ **xl-storage.go** - 存储层特殊处理

### 低优先级修改 (可选)
6. ❌ **erasure-server-pool.go** - 锁定逻辑调整

## 注意事项

1. **兼容性**: 需要确保新旧版本的对象都能正常访问
2. **清理逻辑**: 启动时需要清理遗留的临时目录
3. **错误处理**: 确保异常情况下临时目录能被正确清理
4. **并发安全**: 多个并发上传不应产生冲突

## 建议的实施步骤

1. 先完成高优先级的三个文件修改
2. 测试基本的 PutObject 和多分片上传功能
3. 再处理中优先级的清理和存储层逻辑
4. 最后处理低优先级的锁定逻辑调整
