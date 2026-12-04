# Using AudioRenderer for Playback

<!--Del-->
> **NOTE**
>
> This feature is in beta.
<!--DelEnd-->


[AudioRenderer](../../reference/AudioKit/cj-apis-multimedia-audio.md#class-audiorenderer) plays PCM audio supplied by your application. The application can decode or mix audio before sending it to the stream.

![Common AudioRenderer state transitions](figures/audiorenderer-status-change.png)

## Development Steps

1. Use [AudioStreamInfo](../../reference/AudioKit/cj-apis-multimedia-audio.md#class-audiostreaminfo) to set the sampling rate, channel count, sample format, and encoding. These settings must match the PCM data. Combine the stream information with [AudioRendererInfo](../../reference/AudioKit/cj-apis-multimedia-audio.md#class-audiorendererinfo), which specifies the playback usage, in [AudioRendererOptions](../../reference/AudioKit/cj-apis-multimedia-audio.md#class-audiorendereroptions). Then call `createAudioRenderer()`. On success, the completion callback receives the renderer in the `StatePrepared` state.
2. Register a data callback with `onWriteData()` before calling `start()`. When the system needs data, it supplies an [ArrayBuffer](../../reference/arkinterop/cj-api-array_buffer.md#class-arraybuffer) with `data.byteLength` bytes to fill. Return `Some(AudioDataCallbackResult.Valid)` after filling it. Return `Some(AudioDataCallbackResult.Invalid)` when no data is available.
3. Call `pause()` or `start()` from your playback control flow to pause or resume. Call `drain()` to wait for submitted audio to play, or `flush()` to clear the buffer. Use the completion callback results to decide what to do next.
4. After playback ends, stop playback and release the renderer outside the write callback. After `release()` succeeds, the original object's `state` is `StateReleased`.

> **NOTE**
>
> Fill the buffer and return promptly from the write callback. Perform decoding, file reads, and playback controls such as stopping or releasing outside the callback. When the application runs out of PCM data, it can signal the playback control flow, which can then decide whether to drain buffered audio.

## Complete Example

The following code plays a prepared 48 kHz, mono, 16-bit little-endian PCM buffer. Keep `pcm` stable after calling `startPlayback()`. A successful completion callback returns the renderer. Call `stopPlayback()` when playback is finished. The example pads the last block of PCM data with zeros if necessary.

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.*
import kit.CangjieKit.{ArrayBuffer, AsyncCallback, BusinessException, UInt8Array}

class PcmWriter <: AudioRendererWriteDataCallback {
    private let pcm: ArrayBuffer
    private var offset: Int64 = 0

    init(pcm: ArrayBuffer) {
        this.pcm = pcm
    }

    public open func invoke(err: ?BusinessException, data: ArrayBuffer): ?AudioDataCallbackResult {
        if (err.isSome() || offset >= pcm.byteLength) {
            return Some(AudioDataCallbackResult.Invalid)
        }
        let output = UInt8Array(data)
        let input = UInt8Array(pcm)
        for (i in 0..data.byteLength) {
            if (offset < pcm.byteLength) {
                output[i] = input[offset]
                offset += 1
            } else {
                output[i] = 0
            }
        }
        Some(AudioDataCallbackResult.Valid)
    }
}

func startPlayback(pcm: ArrayBuffer, callback: AsyncCallback<AudioRenderer>): Unit {
    let stream = AudioStreamInfo(AudioChannel.Channel1, AudioEncodingType.EncodingTypeRaw,
        AudioSampleFormat.SampleFormatS16le, AudioSamplingRate.SampleRate48000)
    let info = AudioRendererInfo(StreamUsage.StreamUsageMusic, 0)
    createAudioRenderer(AudioRendererOptions(info, stream)) { createError, data =>
        if (let Some(renderer) <- data) {
            try {
                renderer.onWriteData(PcmWriter(pcm))
                renderer.start { startError, _ =>
                    if (startError.isSome()) {
                        renderer.release { _, _ => () }
                        callback(startError, None)
                    } else {
                        callback(None, Some(renderer))
                    }
                }
            } catch (e: BusinessException) {
                renderer.release { _, _ => () }
                callback(Some(e), None)
            }
        } else {
            callback(createError, None)
        }
    }
}

func stopPlayback(renderer: AudioRenderer, callback: AsyncCallback<Unit>): Unit {
    renderer.stop { stopError, _ =>
        if (stopError.isSome()) {
            callback(stopError, None)
        } else {
            renderer.release(callback)
        }
    }
}
```
