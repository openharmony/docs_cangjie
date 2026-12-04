# 使用SoundPool播放短音频

<!--Del-->
> **说明：**
>
> 当前为Beta阶段。
<!--DelEnd-->

SoundPool适用于播放短音频，例如按键音、提示音和游戏音效。SoundPool将短音频加载到内存中，支持多个音频同时播放，具有较低的播放时延。

使用SoundPool播放短音频的全流程包含：创建SoundPool实例，加载音频资源，播放音频，设置循环/音量/优先级，停止播放，卸载资源，释放实例。

## 开发步骤及注意事项

详细的API说明请参见[SoundPool API参考](../../reference/MediaKit/cj-apis-multimedia_media.md#class-soundpool)。

1. 使用createSoundPool()创建实例。创建时需要指定最大并发流数量和音频渲染参数AudioRendererInfo。

   > **说明：**
   >
   > 当AudioRendererInfo的usage设置为StreamUsageUnknown、StreamUsageMusic、StreamUsageMovie或StreamUsageAudiobook时，SoundPool采用混音模式播放，不会打断其他音频的播放。

2. 设置监听事件。

   - onLoadComplete：可选事件，监听音频加载完成，回调参数为音频资源ID。
   - onPlayFinished：可选事件，监听音频播放完成。
   - onError：必要事件，监听SoundPool错误。

3. 加载音频资源：调用load()，支持传入资源文件描述符或URL。加载完成后通过回调获取soundID。

4. 播放音频：调用play()并传入soundID，通过回调获取streamID。可以在PlayParameters中设置循环次数、左右声道音量和优先级。

5. 播放控制：调用setLoop()、setVolume()、setPriority()调整正在播放的音频流，调用stop()停止播放。

6. 卸载与释放：调用unload()卸载不再使用的音频资源，调用release()销毁SoundPool实例。

> **说明：**
>
> - 同一资源句柄不要同时传给多个SoundPool实例，否则会导致播放异常。
>
> - 播放短音频前需要先完成资源加载，不能使用未加载的soundID调用play()。

## 完整示例

参考以下示例，加载HAP中的短音频并完成播放控制。示例中的context为UIAbilityContext，获取方式请参见[获取UIAbility的上下文信息](../../application-models/cj-uiability-usage.md#获取uiability的上下文信息)。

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
