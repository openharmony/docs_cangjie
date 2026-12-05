# Obtaining Media Metadata with AVMetadataExtractor (Cangjie)

<!--Del-->
> **Note:**
>
> Currently in the beta phase.
<!--DelEnd-->

AVMetadataExtractor can be used to obtain metadata of media assets, such as the title, artist, album, duration, MIME type, and video resolution. This capability supports local media files. The obtained metadata can be used to display media information or assist playback control.

The complete workflow for obtaining metadata includes: creating an AVMetadataExtractor instance, setting the media asset, obtaining metadata, reading metadata fields, and releasing resources.

## Development Steps and Precautions

For detailed API documentation, refer to [AVMetadataExtractor API Reference](../../reference/MediaKit/cj-apis-multimedia_media.md#class-avmetadataextractor).

1. Use createAVMetadataExtractor() to create an instance. After creation, it enters the Idle state.

2. Set the media asset: Set fdSrc, which indicates the file descriptor of the media file.

   > **Note:**
   >
   > - You can use ResourceManager.getRawFd to open the HAP resource file descriptor.
   >
   > - Use AVFileDescriptor when setting fdSrc, and ensure that offset and length are consistent with the source file.
   >
   > - After the resource handle is transferred to AVMetadataExtractor, do not pass the handle to other media instances to avoid read/write contention.

3. Obtain metadata: Call fetchMetadata() and obtain the AVMetadata object through the callback.

4. Read metadata: All fields of AVMetadata are optional. Check whether a field exists before reading it. Common fields include album, artist, duration, mimeType, videoWidth, and videoHeight.

5. Release resources: Call release() to destroy the instance.

## Complete Example

Refer to the following example to read and print the metadata of a media file in HAP. The context in the example is UIAbilityContext. For how to obtain it, see [Obtaining UIAbility Context Information](../../application-models/cj-uiability-usage.md#obtaining-context-information-of-uiability).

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
