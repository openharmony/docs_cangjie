# Playing Short Audio with SoundPool (Cangjie)

<!--Del-->
> **Note:**
>
> Currently in the beta phase.
<!--DelEnd-->

SoundPool is suitable for playing short audio, such as key press sounds, notification sounds, and game sound effects. SoundPool loads short audio into memory, supports simultaneous playback of multiple audio clips, and has low playback latency.

The complete workflow for using SoundPool to play short audio includes: creating a SoundPool instance, loading audio assets, playing audio, setting loop/volume/priority, stopping playback, unloading assets, and releasing the instance.

## Development Steps and Precautions

For detailed API documentation, refer to [SoundPool API Reference](../../reference/MediaKit/cj-apis-multimedia_media.md#class-soundpool).

1. Use createSoundPool() to create an instance. When creating it, you need to specify the maximum number of concurrent streams and the audio rendering parameter AudioRendererInfo.

   > **Note:**
   >
   > When the usage of AudioRendererInfo is set to StreamUsageUnknown, StreamUsageMusic, StreamUsageMovie, or StreamUsageAudiobook, SoundPool plays in mixing mode and does not interrupt the playback of other audio.

2. Set listening events.

   - onLoadComplete: Optional event. Listens for audio loading completion. The callback parameter is the audio asset ID.
   - onPlayFinished: Optional event. Listens for audio playback completion.
   - onError: Mandatory event. Listens for SoundPool errors.

3. Load audio assets: Call load(). You can pass a resource file descriptor or URL. After loading is complete, obtain soundID through the callback.

4. Play audio: Call play() and pass soundID, and obtain streamID through the callback. You can set the number of loops, left and right channel volumes, and priority in PlayParameters.

5. Playback control: Call setLoop(), setVolume(), and setPriority() to adjust the audio stream being played, and call stop() to stop playback.

6. Unload and release: Call unload() to unload audio assets that are no longer used, and call release() to destroy the SoundPool instance.

> **Note:**
>
> - Do not pass the same resource handle to multiple SoundPool instances at the same time; otherwise, playback exceptions will occur.
>
> - Before playing short audio, you must complete asset loading. Do not use an unloaded soundID to call play().

## Complete Example

Refer to the following example to load short audio in HAP and complete playback control. The context in the example is UIAbilityContext. For how to obtain it, see [Obtaining UIAbility Context Information](../../application-models/cj-uiability-usage.md#obtaining-context-information-of-uiability).

<!-- compile -->

```cangjie
// index.cj
import kit.MediaKit.SoundPool
import kit.MediaKit.PlayParameters
import kit.MediaKit.createSoundPool
import kit.AudioKit.AudioRendererInfo
import kit.AudioKit.StreamUsage
import kit.AbilityKit.UIAbilityContext
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback0Argument
import kit.CangjieKit.Callback1Argument
import kit.PerformanceAnalysisKit.Hilog

var soundPool: ?SoundPool = None
var soundId: Int32 = 0
var streamId: Int32 = 0

class LoadCompleteCallback <: Callback1Argument<Int32> {
    public init() {}

    public open func invoke(err: ?BusinessException, loadedSoundId: Int32): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "sound loaded, soundId: ${loadedSoundId}")
        }
    }
}

class PlayFinishedCallback <: Callback0Argument {
    public init() {}

    public open func invoke(err: ?BusinessException): Unit {
        if (err.isNone()) {
            streamId = 0
            Hilog.info(0, "MediaDemo", "play finished")
        }
    }
}

class SoundPoolErrorCallback <: Callback0Argument {
    public init() {}

    public open func invoke(err: ?BusinessException): Unit {
        if (let Some(e) <- err) {
            Hilog.error(0, "MediaDemo", "sound pool error: ${e.code}, ${e.message}")
        }
    }
}

func playSound(): Unit {
    if (let Some(pool) <- soundPool) {
        let params = PlayParameters()
        params.loop = 0
        params.leftVolume = 0.8
        params.rightVolume = 0.8
        params.priority = 0
        let callback: AsyncCallback<Int32> = { err: Option<BusinessException>, data: Option<Int32> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "play failed: ${e.message}")
            } else if (let Some(id) <- data) {
                streamId = id
                Hilog.info(0, "MediaDemo", "start playing, streamId: ${id}")
                setLoop(2)
            }
        }
        pool.play(soundId, callback, params: Some(params))
    }
}

func setLoop(loop: Int32): Unit {
    if (let Some(pool) <- soundPool) {
        if (streamId > 0) {
            let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
                if (let Some(e) <- err) {
                    Hilog.error(0, "MediaDemo", "setLoop failed: ${e.message}")
                }
            }
            pool.setLoop(streamId, loop, callback)
        }
    }
}

func setVolume(volume: Float32): Unit {
    if (let Some(pool) <- soundPool) {
        if (streamId > 0) {
            let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
                if (let Some(e) <- err) {
                    Hilog.error(0, "MediaDemo", "setVolume failed: ${e.message}")
                }
            }
            pool.setVolume(streamId, volume, volume, callback)
        }
    }
}

func stopSound(): Unit {
    if (let Some(pool) <- soundPool) {
        if (streamId > 0) {
            let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
                if (let Some(e) <- err) {
                    Hilog.error(0, "MediaDemo", "stop failed: ${e.message}")
                } else {
                    streamId = 0
                }
            }
            pool.stop(streamId, callback)
        }
    }
}

func releaseSoundPool(): Unit {
    if (let Some(pool) <- soundPool) {
        let releaseCallback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "release failed: ${e.message}")
                return
            }
            soundPool = None
            Hilog.info(0, "MediaDemo", "release sound pool succeeded")
        }
        if (soundId > 0) {
            let unloadCallback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
                if (let Some(e) <- err) {
                    Hilog.error(0, "MediaDemo", "unload failed: ${e.message}")
                }
                soundId = 0
                pool.release(releaseCallback)
            }
            pool.unload(soundId, unloadCallback)
        } else {
            pool.release(releaseCallback)
        }
    }
}

func startSoundPlayback(context: UIAbilityContext): Unit {
    let callback: AsyncCallback<SoundPool> = { err: Option<BusinessException>, data: Option<SoundPool> =>
        if (let Some(e) <- err) {
            Hilog.error(0, "MediaDemo", "createSoundPool failed: ${e.message}")
        } else if (let Some(pool) <- data) {
            soundPool = pool
            pool.onLoadComplete(LoadCompleteCallback())
            pool.onPlayFinished(PlayFinishedCallback())
            pool.onError(SoundPoolErrorCallback())
            try {
                let rawFd = context.resourceManager.getRawFd('sound.mp3')
                let loadCallback: AsyncCallback<Int32> = { err: Option<BusinessException>, data: Option<Int32> =>
                    if (let Some(e) <- err) {
                        Hilog.error(0, "MediaDemo", "load failed: ${e.message}")
                    } else if (let Some(id) <- data) {
                        soundId = id
                        playSound()
                    }
                }
                pool.load(rawFd.fd, rawFd.offset, rawFd.length, loadCallback)
            } catch (e: BusinessException) {
                Hilog.error(0, "MediaDemo", "get raw fd failed: ${e.message}")
            }
        }
    }
    createSoundPool(3, AudioRendererInfo(StreamUsage.StreamUsageMusic, 0), callback)
}
```
