# MinIO Lustre 优化 - 正确的方案

## 问题分析

当前 MinIO 的 RenameData 流程：
1. 先 rename 数据目录：`srcDataPath -> dstDataPath`
2. 再 rename xl.meta 文件：`srcFilePath -> dstFilePath`

这导致了两次跨目录的 rename 操作。

## 优化目标

将两次 rename 合并为一次整个目录的 rename：
- 临时目录：`/bucket/path/to/.minio-tmp.uuid/`
- 最终目录：`/bucket/path/to/object/`
- 一次操作：`rename(.minio-tmp.uuid/, object/)`

## 实现方案

### 1. 修改临时目录结构
原来的结构：
```
minioMetaTmpBucket/
  uuid/
    xl.meta
    datadir/
      part.1
```

新的结构：
```
bucket/path/to/
  .minio-tmp.uuid/
    xl.meta
    datadir/
      part.1
```

### 2. 修改 RenameData 逻辑
在 `xl-storage.go` 中，当检测到源目录是临时目录且在同一 volume 时：
- 跳过分别 rename 数据目录和 xl.meta 的逻辑
- 直接 rename 整个临时目录到最终目录

### 3. 关键修改点

#### A. 检测临时目录
```go
// 在 RenameData 函数开头添加检测
isTempToFinal := srcVolume == dstVolume && 
                strings.HasPrefix(path.Base(srcPath), ".minio-tmp.")
```

#### B. 优化的 rename 逻辑
```go
if isTempToFinal {
    // 直接 rename 整个临时目录
    if err = Rename(srcDirPath, dstDirPath); err != nil {
        return res, osErrToFileErr(err)
    }
    // 跳过后续的分别 rename 逻辑
    return res, nil
} else {
    // 保持原有的两次 rename 逻辑（向后兼容）
    // ... 原有代码
}
```

## 这样的优化效果

1. **从 2 次 rename 减少到 1 次 rename**
2. **rename 操作在同级目录进行，避免跨 MDT**
3. **保持向后兼容，不影响现有的多分片、heal 等功能**
4. **原子性更强，要么成功要么失败，中间状态更少**
