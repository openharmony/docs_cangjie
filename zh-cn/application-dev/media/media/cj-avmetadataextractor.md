# 使用AVMetadataExtractor获取媒体元数据

<!--Del-->
> **说明：**
>
> 当前为Beta阶段。
<!--DelEnd-->

使用AVMetadataExtractor可以获取媒体资源的元数据，例如标题、艺术家、专辑、时长、MIME类型和视频分辨率。该能力支持本地媒体文件，获取到元数据后可用于展示媒体信息或辅助播放控制。

获取元数据的全流程包含：创建AVMetadataExtractor实例，设置媒体资源，获取元数据，读取元数据字段，释放资源。

## 开发步骤及注意事项

详细的API说明请参见[AVMetadataExtractor API参考](../../reference/MediaKit/cj-apis-multimedia_media.md#class-avmetadataextractor)。

1. 使用createAVMetadataExtractor()创建实例，创建完成后进入Idle状态。

2. 设置媒体资源：设置fdSrc，表示媒体文件的文件描述符。

   > **说明：**
   >
   > - 可以使用ResourceManager.getRawFd打开HAP资源文件描述符。
   >
   > - 设置fdSrc时需要使用AVFileDescriptor，并保证offset和length与源文件一致。
   >
   > - 资源句柄转移给AVMetadataExtractor后，不要再将该句柄传给其他媒体实例，避免读写竞争。

3. 获取元数据：调用fetchMetadata()，通过回调获取AVMetadata对象。

4. 读取元数据：AVMetadata的字段均为可选类型，读取前需要判断字段是否存在。常用字段包括album、artist、duration、mimeType、videoWidth和videoHeight。

5. 释放资源：调用release()销毁实例。

## 完整示例

参考以下示例，读取HAP中媒体文件的元数据并打印。示例中的context为UIAbilityContext，获取方式请参见[获取UIAbility的上下文信息](../../application-models/cj-uiability-usage.md#获取uiability的上下文信息)。

<!-- compile -->

```cangjie
// index.cj
import kit.MediaKit.AVMetadataExtractor
import kit.MediaKit.AVMetadata
import kit.MediaKit.AVFileDescriptor
import kit.MediaKit.createAVMetadataExtractor
import kit.AbilityKit.UIAbilityContext
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.PerformanceAnalysisKit.Hilog

var metadataExtractor: ?AVMetadataExtractor = None

func printMetadata(metadata: AVMetadata): Unit {
    if (let Some(title) <- metadata.title) {
        Hilog.info(0, "MediaDemo", "title: ${title}")
    }
    if (let Some(artist) <- metadata.artist) {
        Hilog.info(0, "MediaDemo", "artist: ${artist}")
    }
    if (let Some(album) <- metadata.album) {
        Hilog.info(0, "MediaDemo", "album: ${album}")
    }
    if (let Some(duration) <- metadata.duration) {
        Hilog.info(0, "MediaDemo", "duration: ${duration}")
    }
    if (let Some(mimeType) <- metadata.mimeType) {
        Hilog.info(0, "MediaDemo", "mimeType: ${mimeType}")
    }
    if (let Some(width) <- metadata.videoWidth) {
        Hilog.info(0, "MediaDemo", "videoWidth: ${width}")
    }
    if (let Some(height) <- metadata.videoHeight) {
        Hilog.info(0, "MediaDemo", "videoHeight: ${height}")
    }
}

func releaseExtractor(): Unit {
    if (let Some(extractor) <- metadataExtractor) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "release failed: ${e.message}")
            } else {
                metadataExtractor = None
                Hilog.info(0, "MediaDemo", "release succeeded")
            }
        }
        extractor.release(callback)
    }
}

func extractMetadata(context: UIAbilityContext): Unit {
    let callback: AsyncCallback<AVMetadataExtractor> = { err: Option<BusinessException>, data: Option<AVMetadataExtractor> =>
        if (let Some(e) <- err) {
            Hilog.error(0, "MediaDemo", "createAVMetadataExtractor failed: ${e.message}")
        } else if (let Some(extractor) <- data) {
            metadataExtractor = extractor
            try {
                let rawFd = context.resourceManager.getRawFd('demo.mp4')
                extractor.fdSrc = Some(AVFileDescriptor(rawFd.fd, offset: rawFd.offset, length: rawFd.length))
            } catch (e: BusinessException) {
                Hilog.error(0, "MediaDemo", "set fdSrc failed: ${e.message}")
            }
            let fetchCallback: AsyncCallback<AVMetadata> = { err: Option<BusinessException>, data: Option<AVMetadata> =>
                if (let Some(e) <- err) {
                    Hilog.error(0, "MediaDemo", "fetchMetadata failed: ${e.message}")
                } else if (let Some(metadata) <- data) {
                    printMetadata(metadata)
                }
                releaseExtractor()
            }
            extractor.fetchMetadata(fetchCallback)
        }
    }
    createAVMetadataExtractor(callback)
}
```
