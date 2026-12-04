# 音频会话与设备管理

<!--Del-->
> **说明：**
>
> 当前为Beta阶段。
<!--DelEnd-->


使用 [getAudioManager()](../../reference/AudioKit/cj-apis-multimedia-audio.md#func-getaudiomanager) 获取音频管理器，可进一步使用会话、路由、音量和音频流管理能力。

## 开发步骤

1. 调用 `getSessionManager()` 获取会话管理器。使用 [AudioSessionStrategy](../../reference/AudioKit/cj-apis-multimedia-audio.md#class-audiosessionstrategy) 指定并发模式，并调用 `activateAudioSession()`。例如，`ConcurrencyMixWithOthers` 请求与允许并发的其他音频流混音。系统根据当前音频场景和策略处理焦点、并发和路由。
2. 调用 `onAudioSessionDeactivated()` 监听会话停用事件。根据事件的 `reason` 处理焦点被抢占或会话超时等情况。
3. 调用 `getRoutingManager()` 获取路由管理器。使用 `getDevicesSync()` 根据 [DeviceFlag](../../reference/AudioKit/cj-apis-multimedia-audio.md#enum-deviceflag) 查询输入或输出设备，使用 `onDeviceChange()` 监听设备连接或断开。`DeviceChangeAction.deviceDescriptors` 描述此次变化涉及的设备。
4. 调用 `getVolumeManager()` 获取音量管理器。使用 `getVolumeGroupManagerSync()` 获取默认音量组，查询指定音频类型的当前音量、音量范围和静音状态。
5. 业务结束后，用注册时的回调对象注销监听，再调用 `deactivateAudioSession()`。省略 `off…` 的回调参数会移除该事件的全部监听。

## 完整示例

以下代码演示查询输出设备和媒体音量，以及注册会话停用、设备变化监听。应用应保留从同一个 `AudioManager` 获取的管理器及监听对象，以便在业务结束时取消相应订阅。

<!--compile-->

```cangjie
// index.cj

import kit.AudioKit.*
import kit.CangjieKit.{AsyncCallback, BusinessException, Callback1Argument}
import kit.PerformanceAnalysisKit.Hilog

func queryAudioInfo(manager: AudioManager): Unit {
    let routing = manager.getRoutingManager()
    for (device in routing.getDevicesSync(DeviceFlag.OutputDevicesFlag)) {
        Hilog.info(0, "AudioDemo", "Output device: ${device.deviceType}")
    }
    let volume = manager.getVolumeManager().getVolumeGroupManagerSync(DEFAULT_VOLUME_GROUP_ID)
    let media = AudioVolumeType.Media
    Hilog.info(0, "AudioDemo", "Media volume: ${volume.getVolumeSync(media)}")
    Hilog.info(0, "AudioDemo", "Media range: ${volume.getMinVolumeSync(media)}–${volume.getMaxVolumeSync(media)}")
    Hilog.info(0, "AudioDemo", "Media muted: ${volume.isMuteSync(media)}")
}

func activateSession(session: AudioSessionManager, routing: AudioRoutingManager,
    sessionListener: Callback1Argument<AudioSessionDeactivatedEvent>,
    deviceListener: Callback1Argument<DeviceChangeAction>, callback: AsyncCallback<Unit>): Unit {
    session.onAudioSessionDeactivated(sessionListener)
    routing.onDeviceChange(DeviceFlag.OutputDevicesFlag, deviceListener)
    let strategy = AudioSessionStrategy(AudioConcurrencyMode.ConcurrencyMixWithOthers)
    session.activateAudioSession(strategy, callback)
}

func deactivateSession(session: AudioSessionManager, routing: AudioRoutingManager,
    sessionListener: Callback1Argument<AudioSessionDeactivatedEvent>,
    deviceListener: Callback1Argument<DeviceChangeAction>, callback: AsyncCallback<Unit>): Unit {
    routing.offDeviceChange(callback: Some(deviceListener))
    session.offAudioSessionDeactivated(callback: Some(sessionListener))
    session.deactivateAudioSession(callback)
}
```
