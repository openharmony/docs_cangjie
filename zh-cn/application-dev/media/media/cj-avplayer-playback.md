# 使用AVPlayer播放音视频

<!--Del-->
> **说明：**
>
> 当前为Beta阶段。
<!--DelEnd-->

使用AVPlayer可以实现端到端播放原始媒体资源。本开发指导将以播放一个本地音频资源为例，向开发者讲解AVPlayer的相关功能。视频播放与音频播放共用同一套接口，区别在于视频播放还需要为播放器设置显示窗口。

播放的全流程包含：创建AVPlayer实例，设置播放资源，准备播放，播放控制（播放、暂停、跳转、停止），释放资源。

**图1** 播放状态变化示意图

![Playback status change](figures/playback-status-change.png)

状态的详细说明请参考[AVPlayerState](../../reference/MediaKit/cj-apis-multimedia_media.md#enum-avplayerstate)。当播放处于prepared / playing / paused / completed状态时，播放引擎处于工作状态，这需要占用系统大量的运行内存。当客户端暂时不使用播放器时，调用reset()或release()回收内存资源，做好资源利用。

## 开发步骤及注意事项

详细的API说明请参见[AVPlayer API参考](../../reference/MediaKit/cj-apis-multimedia_media.md#class-avplayer)。

1. 使用createAVPlayer()创建实例，创建完成后AVPlayer进入Idle状态。

2. 设置业务需要的监听事件。建议在设置资源之前完成监听注册，避免遗漏资源设置过程中上报的事件。

   - onStateChange：必要事件，监听AVPlayerState状态变化。
   - onError：必要事件，监听播放错误。
   - onTimeUpdate：可选事件，监听播放进度，用于刷新进度条。

3. 设置资源：需要设置属性fdSrc（表示文件描述符）或url（表示网络地址）。设置完成后AVPlayer进入Initialized状态。

   > **说明：**
   >
   > 开发者需根据实际情况确认资源有效性并设置数据源：
   >
   > - 可以使用ResourceManager.getRawFd打开HAP资源文件描述符，使用方法请参见[ResourceManager API参考](../../reference/LocalizationKit/cj-apis-resource_manager.md#func-getrawfdstring)。
   >
   > - 也可以使用应用沙箱路径访问对应资源，请参见[获取应用文件路径](../../file-management/cj-app-sandbox-directory.md#应用文件目录与应用文件路径)。
   >
   > - 使用网络地址时需要申请ohos.permission.INTERNET权限。
   >
   > - 不同AVPlayer实例如果需要操作同一资源，需要多次打开文件描述符，不要共用同一文件描述符。

4. 准备播放：调用prepare()，AVPlayer进入Prepared状态。准备完成后可以获取duration并设置音量。

5. 播放控制：调用play()、pause()、seek()、stop()完成播放、暂停、跳转和停止操作。

   > **说明：**
   >
   > 播放控制接口必须严格按照状态机调用。例如只能在Prepared、Paused或Completed状态下调用play()，只能在Playing状态下调用pause()。

6. 释放资源：调用release()销毁实例，释放播放资源。

## 完整示例

参考以下示例，设置文件描述符并完成一段音频资源的播放控制。示例中的context为UIAbilityContext，获取方式请参见[获取UIAbility的上下文信息](../../application-models/cj-uiability-usage.md#获取uiability的上下文信息)。

<!-- compile -->

```cangjie
// index.cj
import kit.MediaKit.*
import kit.AbilityKit.UIAbilityContext
import kit.CangjieKit.AsyncCallback
import kit.CangjieKit.BusinessException
import kit.CangjieKit.Callback0Argument
import kit.CangjieKit.Callback1Argument
import kit.CangjieKit.Callback2Argument
import kit.PerformanceAnalysisKit.Hilog

var avPlayer: ?AVPlayer = None

class PlayerStateChangeCallback <: Callback2Argument<AVPlayerState, StateChangeReason> {
    public init() {}

    public open func invoke(err: ?BusinessException, state: AVPlayerState, reason: StateChangeReason): Unit {
        if (let Some(e) <- err) {
            Hilog.error(0, "MediaDemo", "state change failed: ${e.message}")
            return
        }
        Hilog.info(0, "MediaDemo", "state: ${state}, reason: ${reason}")
        match (state) {
            case AVPlayerState.Initialized => preparePlayer()
            case AVPlayerState.Prepared => playPlayer()
            case _ => ()
        }
    }
}

class PlayerErrorCallback <: Callback0Argument {
    public init() {}

    public open func invoke(err: ?BusinessException): Unit {
        if (let Some(e) <- err) {
            Hilog.error(0, "MediaDemo", "player error: ${e.code}, ${e.message}")
        }
    }
}

class PlayerTimeUpdateCallback <: Callback1Argument<Int32> {
    public init() {}

    public open func invoke(err: ?BusinessException, timeMs: Int32): Unit {
        if (err.isNone()) {
            Hilog.info(0, "MediaDemo", "current time: ${timeMs} ms")
        }
    }
}

func preparePlayer(): Unit {
    if (let Some(player) <- avPlayer) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "prepare failed: ${e.message}")
            } else {
                Hilog.info(0, "MediaDemo", "prepare succeeded")
            }
        }
        player.prepare(callback)
    }
}

func playPlayer(): Unit {
    if (let Some(player) <- avPlayer) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "play failed: ${e.message}")
            } else {
                Hilog.info(0, "MediaDemo", "play succeeded")
            }
        }
        player.play(callback)
    }
}

func pausePlayer(): Unit {
    if (let Some(player) <- avPlayer) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "pause failed: ${e.message}")
            }
        }
        player.pause(callback)
    }
}

func seekPlayer(positionMs: Int32): Unit {
    if (let Some(player) <- avPlayer) {
        player.seek(positionMs, mode: Some(SeekMode.SeekPrevSync))
    }
}

func stopPlayer(): Unit {
    if (let Some(player) <- avPlayer) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "stop failed: ${e.message}")
            }
        }
        player.stop(callback)
    }
}

func releasePlayer(): Unit {
    if (let Some(player) <- avPlayer) {
        let callback: AsyncCallback<Unit> = { err: Option<BusinessException>, data: Option<Unit> =>
            if (let Some(e) <- err) {
                Hilog.error(0, "MediaDemo", "release failed: ${e.message}")
            } else {
                avPlayer = None
                Hilog.info(0, "MediaDemo", "release succeeded")
            }
        }
        player.release(callback)
    }
}

func startPlayback(context: UIAbilityContext): Unit {
    let callback: AsyncCallback<AVPlayer> = { err: Option<BusinessException>, data: Option<AVPlayer> =>
        if (let Some(e) <- err) {
            Hilog.error(0, "MediaDemo", "createAVPlayer failed: ${e.message}")
        } else if (let Some(player) <- data) {
            avPlayer = player
            player.onStateChange(PlayerStateChangeCallback())
            player.onError(PlayerErrorCallback())
            player.onTimeUpdate(PlayerTimeUpdateCallback())
            try {
                let rawFd = context.resourceManager.getRawFd('demo.mp3')
                player.fdSrc = Some(AVFileDescriptor(rawFd.fd, offset: rawFd.offset, length: rawFd.length))
            } catch (e: BusinessException) {
                Hilog.error(0, "MediaDemo", "set fdSrc failed: ${e.message}")
            }
        }
    }
    createAVPlayer(callback)
}
```
