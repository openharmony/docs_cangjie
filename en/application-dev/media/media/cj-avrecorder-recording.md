# Recording Audio and Video with AVRecorder (Cangjie)

<!--Del-->
> **Note:**
>
> Currently in the beta phase.
<!--DelEnd-->

AVRecorder can be used to record audio and video. This development guide uses recording an audio file as an example to describe AVRecorder-related functions. Video recording and audio recording share the same set of APIs; the difference is that video recording also requires setting video encoding parameters and obtaining the input Surface of the camera.

The complete recording workflow includes: creating an AVRecorder instance, configuring recording parameters, preparing for recording, starting recording, pausing/resuming recording, stopping recording, and releasing resources.

**Figure 1** Recording status change

![Recording status change](figures/audio-recording-status-change.png)

For details about the states, refer to [AVRecorderState](../../reference/MediaKit/cj-apis-multimedia_media.md#enum-avrecorderstate).

## Development Steps and Precautions

For detailed API documentation, refer to [AVRecorder API Reference](../../reference/MediaKit/cj-apis-multimedia_media.md#class-avrecorder).

1. Request the ohos.permission.MICROPHONE microphone permission. Recording audio with the microphone requires user authorization.

2. Use createAVRecorder() to create an instance. After creation, AVRecorder enters the Idle state.

3. Set listening events.

   - onStateChange: Mandatory event. Listens for AVRecorderState changes.
   - onError: Mandatory event. Listens for recording errors.

4. Configure recording parameters: Create an AVRecorderConfig object and set AVRecorderProfile.

   - For audio-only recording, set audioBitrate, audioChannels, audioCodec, audioSampleRate, and fileFormat, and set audioSourceType to microphone.
   - For video recording, also set videoBitrate, videoFrameWidth, videoFrameHeight, videoFrameRate, and videoCodec, and set videoSourceType to Surface.
   - url is used to specify the output file path. It must start with fd:// and be concatenated with the file descriptor.

5. Prepare for recording: Call prepare(). AVRecorder enters the Prepared state.

6. Start recording: Call start(). AVRecorder enters the Started state. During recording, you can call pause() and resume() to pause and resume recording.

7. Stop recording: Call stop(). AVRecorder enters the Stopped state.

8. Release resources: Call release() to destroy the instance and close the output file.

> **Note:**
>
> - The instance cannot be released directly during recording. You must call stop() to stop recording first.
>
> - The output file descriptor can be closed only after release(); otherwise, recording file writing will fail.
>
> - For video recording, you need to call getInputSurface() first to obtain the input Surface and pass it to the camera module. This process depends on the camera module and is not covered in this example.

## Complete Example

Refer to the following example to complete recording and releasing of an audio segment. The context in the example is UIAbilityContext. For how to obtain it, see [Obtaining UIAbility Context Information](../../application-models/cj-uiability-usage.md#obtaining-context-information-of-uiability).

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
