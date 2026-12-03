# 图片选择器使用指导（PhotoViewPicker）

当用户需要分享图片、视频等文件时，开发者可以通过PhotoViewPicker拉起系统图库，让用户自行选择待分享的资源，完成分享。此接口本身无需申请权限，目前适用于界面UIAbility，使用窗口组件触发。

## 开发步骤

1. 导入选择器模块。
2. 创建图片-视频类型文件选择选项实例。
3. 配置可选的媒体文件类型和媒体文件的最大数目。
4. 创建图库选择器实例，调用[select](../../reference/MediaLibraryKit/cj-apis-file-photo_access_helper.md#func-selectphotoselectoptions-asynccallbackphotoselectresult)接口拉起图库界面进行文件选择。文件选择成功后，通过callback返回[PhotoSelectResult](../../reference/MediaLibraryKit/cj-apis-file-photo_access_helper.md#class-photoselectresult)结果集。

<!-- compile -->

```cangjie
import kit.MediaLibraryKit.*
import kit.CangjieKit.*
import kit.PerformanceAnalysisKit.Hilog

func example() {
    let photoSelectOptions = PhotoSelectOptions()
    photoSelectOptions.maxSelectNumber = 5
    photoSelectOptions.mimeType = PhotoViewMimeTypes.ImageVideoType
    photoSelectOptions.isPhotoTakingSupported = true

    let photoViewPicker = PhotoViewPicker()
    photoViewPicker.select(photoSelectOptions, {err: Option<BusinessException>, data: Option<PhotoSelectResult> =>
        match (data) {
            case Some(result) =>
                // 文件选择成功后，返回PhotoSelectResult结果集
                Hilog.info(0, "test", "选择成功，返回结果: ${result.photoUris.size}")
            case None =>
                Hilog.error(0, "test", "select error: ${err.getOrThrow().code}")
        }
    })
}
```

select返回的uri权限是只读权限，可以根据结果集中uri进行读取文件数据操作。注意不能在picker的回调里直接使用此uri进行打开文件操作，需要定义一个全局变量保存uri，类似使用一个按钮去触发打开文件。

## 指定URI读取文件数据

1. 待界面从图库返回后，再通过一个类似按钮的组件去调用其他函数，通过[getAssets](../../reference/MediaLibraryKit/cj-apis-file-photo_access_helper.md#func-getassetsfetchoptions-1)接口查询选中资产。
2. 遍历结果集获取资产信息，结合文件管理接口（fileIo）以只读方式打开文件并读取数据，读取完成后关闭fd。

<!-- compile -->

```cangjie
import kit.MediaLibraryKit.*
import kit.AbilityKit.*
import kit.ArkData.*

var ctx = Option<UIAbilityContext>.None

func example(selectedUris: Array<String>) {
    let context = ctx.getOrThrow()

    let helper = getPhotoAccessHelper(context)
    for (uri in selectedUris) {
        let predicates = DataSharePredicates()
        predicates.equalTo("uri", VBValueType.StringValue(uri))
        let fetchOptions = FetchOptions(["uri"], predicates)
        let fetchResult = helper.getAssets(fetchOptions)
        let count = fetchResult.getCount()
        for (_ in 0..count) {
            // Process each selected asset as required by the service, for example, reading the file via fileIo in read-only mode
        }
        fetchResult.close()
    }
}
```

<!-- compile -->

```cangjie
// main_ability.cj
import kit.AbilityKit.*
import kit.PerformanceAnalysisKit.Hilog
import kit.ArkUI.WindowStage

class MainAbility <: UIAbility {
    public init() {
        super()
        registerSelf()
    }

    public override func onCreate(want: Want, launchParam: LaunchParam): Unit {
        Hilog.info(1, "info", "MainAbility OnCreated.${want.abilityName}")
        match (launchParam.launchReason) {
            case LaunchReason.StartAbility => Hilog.info(1, "info", "START_ABILITY")
            case _ => ()
        }
    }

    public override func onWindowStageCreate(windowStage: WindowStage): Unit {
        Hilog.info(1, "info", "MainAbility onWindowStageCreate.")
        windowStage.loadContent("EntryView")
        ctx = this.context
    }
}
```
