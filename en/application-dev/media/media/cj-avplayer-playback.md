# Playing Audio and Video with AVPlayer (Cangjie)

<!--Del-->
> **Note:**
>
> Currently in the beta phase.
<!--DelEnd-->

AVPlayer can be used to implement end-to-end playback of original media assets. This development guide uses playing a local audio asset as an example to describe AVPlayer-related functions. Video playback and audio playback share the same set of APIs; the difference is that video playback also requires setting a display window for the player.

The complete playback workflow includes: creating an AVPlayer instance, setting the playback asset, preparing for playback, playback control (play, pause, seek, stop), and releasing resources.

**Figure 1** Playback status change

![Playback status change](figures/playback-status-change.png)

For details about the states, refer to [AVPlayerState](../../reference/MediaKit/cj-apis-multimedia_media.md#enum-avplayerstate). When the player is in the prepared / playing / paused / completed state, the playback engine is in working state, which occupies a large amount of system running memory. When the player is temporarily unused, call reset() or release() to reclaim memory resources.

## Development Steps and Precautions

For detailed API documentation, refer to [AVPlayer API Reference](../../reference/MediaKit/cj-apis-multimedia_media.md#class-avplayer).

1. Use createAVPlayer() to create an instance. After creation, AVPlayer enters the Idle state.

2. Set the listening events required by the service. It is recommended to complete listener registration before setting the asset to avoid missing events reported during asset setting.

   - onStateChange: Mandatory event. Listens for AVPlayerState changes.
   - onError: Mandatory event. Listens for playback errors.
   - onTimeUpdate: Optional event. Listens for playback progress and is used to refresh the progress bar.

3. Set the asset: Set the fdSrc property (indicating the file descriptor) or url (indicating the network address). After the setting is complete, AVPlayer enters the Initialized state.

   > **Note:**
   >
   > Developers need to confirm asset validity and set the data source based on actual conditions:
   >
   > - You can use ResourceManager.getRawFd to open the HAP resource file descriptor. For usage, see [ResourceManager API Reference](../../reference/LocalizationKit/cj-apis-resource_manager.md#func-getrawfdstring).
   >
   > - You can also access the corresponding asset through the application sandbox path. See [Obtaining Application File Paths](../../file-management/cj-app-sandbox-directory.md#application-file-directory-and-application-file-path).
   >
   > - When using a network address, you need to request the ohos.permission.INTERNET permission.
   >
   > - If different AVPlayer instances need to operate on the same asset, open the file descriptor multiple times. Do not share the same file descriptor.

4. Prepare for playback: Call prepare(). AVPlayer enters the Prepared state. After preparation is complete, you can obtain duration and set the volume.

5. Playback control: Call play(), pause(), seek(), and stop() to complete playback, pause, seek, and stop operations.

   > **Note:**
   >
   > Playback control APIs must be called strictly according to the state machine. For example, play() can be called only in the Prepared, Paused, or Completed state, and pause() can be called only in the Playing state.

6. Release resources: Call release() to destroy the instance and release playback resources.

## Complete Example

Refer to the following example to set a file descriptor and complete playback control of an audio asset. The context in the example is UIAbilityContext. For how to obtain it, see [Obtaining UIAbility Context Information](../../application-models/cj-uiability-usage.md#obtaining-context-information-of-uiability).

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
