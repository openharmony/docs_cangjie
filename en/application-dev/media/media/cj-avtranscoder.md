# Transcoding Audio and Video with AVTranscoder (Cangjie)

<!--Del-->
> **Note:**
>
> Currently in the beta phase.
<!--DelEnd-->

AVTranscoder can be used to transcode a source media file into an output file with the specified encoding format and container format. During transcoding, you can adjust the video resolution, bitrate, and audio and video encoding formats.

The complete transcoding workflow includes: creating an AVTranscoder instance, setting the source file descriptor and destination file descriptor, configuring transcoding parameters, preparing for transcoding, starting transcoding, pausing/resuming/canceling transcoding, and releasing resources.

## Development Steps and Precautions

For detailed API documentation, refer to [AVTranscoder API Reference](../../reference/MediaKit/cj-apis-multimedia_media.md#class-avtranscoder).

1. Use createAVTranscoder() to create an instance. After creation, AVTranscoder enters the Idle state.

2. Set listening events.

   - onComplete: Mandatory event. Listens for transcoding completion. After transcoding is complete, you need to call release() to release the instance.
   - onError: Mandatory event. Listens for transcoding errors.
   - onProgressUpdate: Optional event. Listens for transcoding progress. The progress value is an integer from 0 to 100.

3. Set the source asset and destination asset: use AVFileDescriptor to specify the source media file descriptor in fdSrc, and ensure that offset and length are consistent with the source file. fdDst is the destination media file descriptor, whose type is Int32.

4. Configure transcoding parameters: Create an AVTranscoderConfig object and set the container format of the output file. The video and audio encoding formats, bitrate, and output resolution are optional parameters. If not set, default values are used.

   > **Note:**
   >
   > - Currently, the output container format supports MP4 (video transcoding) and M4A (audio-only transcoding), video encoding supports AVC and HEVC, and audio encoding supports AAC.
   >
   > - The output file must be created and kept open before prepare() is called. The file descriptor can be closed only after transcoding is complete.

5. Prepare for transcoding: Call prepare(). start() can be called only after preparation is complete.

6. Start transcoding: Call start(). During transcoding, you can call pause() and resume() to pause and resume, or call cancel() to cancel this transcoding.

7. Release resources: After transcoding is complete or canceled, call release() to destroy the instance and close the input and output file descriptors.

## Complete Example

Refer to the following example to transcode a video in HAP resources and write it to the application sandbox. The context in the example is UIAbilityContext. For how to obtain it, see [Obtaining UIAbility Context Information](../../application-models/cj-uiability-usage.md#obtaining-context-information-of-uiability).

<!-- compile -->

```cangjie
// index.cj
import kit.MediaKit.*
import kit.AbilityKit.UIAbilityContext
import kit.CoreFileKit.File
import kit.CoreFileKit.FileIo
import kit.CoreFileKit.OpenMode
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback0Argument
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

var avTranscoder: ?AVTranscoder = None
var outputFile: ?File = None

class TranscoderCompleteCallback <: Callback0Argument {
    public init() {}

    public open func invoke(err: ?BusinessException): Unit {
        if (let Some(e) <- err) {
            Hilog.error(0, "MediaDemo", "transcode complete error: ${e.message}")
            return
        }
        Hilog.info(0, "MediaDemo", "transcode completed")
        releaseTranscoder()
    }
}

class TranscoderErrorCallback <: Callback0Argument {
    public init() {}

    public open func invoke(err: ?BusinessException): Unit {
        if (let Some(e) <- err) {
            Hilog.error(0, "MediaDemo", "transcoder error: ${e.code}, ${e.message}")
        }
    }
}

class TranscoderProgressCallback <: Callback1Argument<Int32> {
    public init() {}

    public open func invoke(err: ?BusinessException, progress: Int32): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "transcode progress: ${progress}")
        }
    }
}

func releaseTranscoder(): Unit {
    if (let Some(transcoder) <- avTranscoder) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "release failed: ${e.message}")
                return
            }
            if (let Some(file) <- outputFile) {
                try {
                    FileIo.close(file)
                } catch (e: BusinessException) {
                    Hilog.error(0, "MediaDemo", "close file failed: ${e.message}")
                }
                outputFile = None
            }
            avTranscoder = None
            Hilog.info(0, "MediaDemo", "release transcoder succeeded")
        }
        transcoder.release(callback)
    }
}

func pauseTranscoding(): Unit {
    if (let Some(transcoder) <- avTranscoder) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "pause failed: ${e.message}")
            }
        }
        transcoder.pause(callback)
    }
}

func resumeTranscoding(): Unit {
    if (let Some(transcoder) <- avTranscoder) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "resume failed: ${e.message}")
            }
        }
        transcoder.resume(callback)
    }
}

func cancelTranscoding(): Unit {
    if (let Some(transcoder) <- avTranscoder) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "cancel failed: ${e.message}")
            }
        }
        transcoder.cancel(callback)
    }
}

func startTranscoding(context: UIAbilityContext): Unit {
    try {
        outputFile = FileIo.open(context.filesDir + '/transcoded_example.mp4',
            mode: OpenMode.READ_WRITE | OpenMode.CREATE)
    } catch (e: BusinessException) {
        Hilog.error(0, "MediaDemo", "open output file failed: ${e.message}")
        return
    }
    let callback: AsyncCallback<AVTranscoder> = { err: Option<BusinessException>, data: Option<AVTranscoder> =>
        if (let Some(e) <- err) {
            Hilog.error(0, "MediaDemo", "createAVTranscoder failed: ${e.message}")
        } else if (let Some(transcoder) <- data) {
            avTranscoder = transcoder
            transcoder.onComplete(TranscoderCompleteCallback())
            transcoder.onError(TranscoderErrorCallback())
            transcoder.onProgressUpdate(TranscoderProgressCallback())
            try {
                let rawFd = context.resourceManager.getRawFd('input.mp4')
                transcoder.fdSrc = AVFileDescriptor(rawFd.fd, offset: rawFd.offset, length: rawFd.length)
                if (let Some(file) <- outputFile) {
                    transcoder.fdDst = file.fd
                }
            } catch (e: BusinessException) {
                Hilog.error(0, "MediaDemo", "set transcoder fd failed: ${e.message}")
            }
            let config = AVTranscoderConfig(
                fileFormat: Some(ContainerFormatType.CftMpeg4),
                videoCodec: Some(CodecMimeType.VideoAvc),
                audioCodec: Some(CodecMimeType.AudioAac)
            )
            let prepareCallback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
                if (let Some(e) <- err) {
                    Hilog.error(0, "MediaDemo", "prepare failed: ${e.message}")
                } else {
                    startTranscodeInternal()
                }
            }
            transcoder.prepare(config, prepareCallback)
        }
    }
    createAVTranscoder(callback)
}

func startTranscodeInternal(): Unit {
    if (let Some(transcoder) <- avTranscoder) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "start failed: ${e.message}")
            } else {
                Hilog.info(0, "MediaDemo", "start transcoding succeeded")
            }
        }
        transcoder.start(callback)
    }
}
```
