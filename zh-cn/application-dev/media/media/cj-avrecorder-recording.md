# 使用AVRecorder录制音视频

<!--Del-->
> **说明：**
>
> 当前为Beta阶段。
<!--DelEnd-->

使用AVRecorder可以实现音频和视频的录制。本开发指导将以录制一个音频文件为例，向开发者讲解AVRecorder的相关功能。视频录制与音频录制共用同一套接口，区别在于视频录制还需要设置视频编码参数并获取摄像头的输入Surface。

录制的全流程包含：创建AVRecorder实例，配置录制参数，准备录制，开始录制，暂停/恢复录制，停止录制，释放资源。

**图1** 录制状态变化示意图

![Recording status change](figures/audio-recording-status-change.png)

状态的详细说明请参考[AVRecorderState](../../reference/MediaKit/cj-apis-multimedia_media.md#enum-avrecorderstate)。

## 开发步骤及注意事项

详细的API说明请参见[AVRecorder API参考](../../reference/MediaKit/cj-apis-multimedia_media.md#class-avrecorder)。

1. 申请麦克风权限ohos.permission.MICROPHONE，使用麦克风录制音频需要用户授权。

2. 使用createAVRecorder()创建实例，创建完成后AVRecorder进入Idle状态。

3. 设置监听事件。

   - onStateChange：必要事件，监听AVRecorderState状态变化。
   - onError：必要事件，监听录制错误。

4. 配置录制参数：创建AVRecorderConfig对象，并设置AVRecorderProfile。

   - 纯音频录制时，需要设置audioBitrate、audioChannels、audioCodec、audioSampleRate、fileFormat，并将audioSourceType设置为麦克风。
   - 视频录制时，还需要设置videoBitrate、videoFrameWidth、videoFrameHeight、videoFrameRate、videoCodec，并将videoSourceType设置为Surface。
   - url用于指定输出文件路径，需要以fd://开头并拼接文件描述符。

5. 准备录制：调用prepare()，AVRecorder进入Prepared状态。

6. 开始录制：调用start()，AVRecorder进入Started状态。录制过程中可以调用pause()和resume()暂停和恢复录制。

7. 停止录制：调用stop()，AVRecorder进入Stopped状态。

8. 释放资源：调用release()销毁实例，并关闭输出文件。

> **说明：**
>
> - 录制过程中不能直接释放实例，需要先调用stop()停止录制。
>
> - 输出文件描述符在release()之后才能关闭，否则会导致录制文件写入失败。
>
> - 视频录制需要先调用getInputSurface()获取输入Surface并交给相机模块，该流程依赖相机模块，不在本示例中展开。

## 完整示例

参考以下示例，完成一段音频的录制与释放。示例中的context为UIAbilityContext，获取方式请参见[获取UIAbility的上下文信息](../../application-models/cj-uiability-usage.md#获取uiability的上下文信息)。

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
import kit.CangjieKit.Callback2Argument
import kit.PerformanceAnalysisKit.Hilog

var avRecorder: ?AVRecorder = None
var outputFile: ?File = None

class RecorderStateChangeCallback <: Callback2Argument<AVRecorderState, StateChangeReason> {
    public init() {}

    public open func invoke(err: ?BusinessException, state: AVRecorderState, reason: StateChangeReason): Unit {
        if (let Some(e) <- err) {
            Hilog.error(0, "MediaDemo", "state change failed: ${e.message}")
            return
        }
        Hilog.info(0, "MediaDemo", "recorder state: ${state}, reason: ${reason}")
        match (state) {
            case AVRecorderState.Prepared => startRecording()
            case _ => ()
        }
    }
}

class RecorderErrorCallback <: Callback0Argument {
    public init() {}

    public open func invoke(err: ?BusinessException): Unit {
        if (let Some(e) <- err) {
            Hilog.error(0, "MediaDemo", "recorder error: ${e.code}, ${e.message}")
        }
    }
}

func startRecording(): Unit {
    if (let Some(recorder) <- avRecorder) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "start failed: ${e.message}")
            } else {
                Hilog.info(0, "MediaDemo", "start recording succeeded")
            }
        }
        recorder.start(callback)
    }
}

func pauseRecording(): Unit {
    if (let Some(recorder) <- avRecorder) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "pause failed: ${e.message}")
            }
        }
        recorder.pause(callback)
    }
}

func resumeRecording(): Unit {
    if (let Some(recorder) <- avRecorder) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "resume failed: ${e.message}")
            }
        }
        recorder.resume(callback)
    }
}

func stopRecording(): Unit {
    if (let Some(recorder) <- avRecorder) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "stop failed: ${e.message}")
            } else {
                Hilog.info(0, "MediaDemo", "stop recording succeeded")
            }
        }
        recorder.stop(callback)
    }
}

func releaseRecorder(): Unit {
    if (let Some(recorder) <- avRecorder) {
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
            avRecorder = None
            Hilog.info(0, "MediaDemo", "release recorder succeeded")
        }
        recorder.release(callback)
    }
}

func startAudioRecording(context: UIAbilityContext): Unit {
    try {
        outputFile = FileIo.open(context.filesDir + '/audio_example.m4a',
            mode: OpenMode.READ_WRITE | OpenMode.CREATE)
    } catch (e: BusinessException) {
        Hilog.error(0, "MediaDemo", "open output file failed: ${e.message}")
        return
    }
    let callback: AsyncCallback<AVRecorder> = { err: Option<BusinessException>, data: Option<AVRecorder> =>
        if (let Some(e) <- err) {
            Hilog.error(0, "MediaDemo", "createAVRecorder failed: ${e.message}")
        } else if (let Some(recorder) <- data) {
            avRecorder = recorder
            recorder.onStateChange(RecorderStateChangeCallback())
            recorder.onError(RecorderErrorCallback())
            let profile = AVRecorderProfile()
            profile.audioBitrate = Some(112000)
            profile.audioChannels = Some(2)
            profile.audioCodec = Some(CodecMimeType.AudioAac)
            profile.audioSampleRate = Some(48000)
            profile.fileFormat = Some(ContainerFormatType.CftMpeg4a)
            if (let Some(file) <- outputFile) {
                let config = AVRecorderConfig(profile, 'fd://' + file.fd.toString(),
                    audioSourceType: Some(AudioSourceType.AudioSourceTypeMic))
                let prepareCallback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
                    if (let Some(e) <- err) {
                        Hilog.error(0, "MediaDemo", "prepare failed: ${e.message}")
                    }
                }
                recorder.prepare(config, prepareCallback)
            }
        }
    }
    createAVRecorder(callback)
}
```
