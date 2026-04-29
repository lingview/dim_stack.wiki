## 智能图片压缩
> 系统提供图片智能压缩功能，可以在系统配置中开启
>

![](./images/smart_image_compression_config.png)

### 压缩规则
注：对于小于1MB的jpg/png图片会跳过压缩，webp图片也不会压缩（因为足够小）

#### JPEG 图片：
+ ≤ 2MB → 质量 0.55
+ ≤ 5MB → 质量 0.45
+ 5MB → 质量 0.35

#### 其他格式（转 JPEG）：
+ ≤ 500KB → 质量 0.7
+ ≤ 2MB → 质量 0.6
+ ≤ 5MB → 质量 0.5
+ 5MB → 质量 0.4

### 处理策略
图片会在第一次加载预览的时候进行压缩，正常情况下在编辑器上传后就会进入压缩队列（老版本升级后会在图片第一次被访问时加入压缩队列）

如果需要获取原图需要在图片url后面加入?download=true，例如：

```plain
https://apilinks.cn/file/5561656e3db242a6bf342714f08855ab?download=true
```

为了方便操作系统也在文章阅读器的图片查看功能中添加了**下载原图**功能：

![](./images/article_reader_download_original_image.png)