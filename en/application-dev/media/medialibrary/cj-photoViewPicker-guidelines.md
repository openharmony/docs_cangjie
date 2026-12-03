# Selecting Media Library Resources Using the Picker (PhotoViewPicker)

When the user needs to share images, videos, or other files, the developer can launch the system gallery through PhotoViewPicker and let the user select the resources to share. This API does not require any permission and is currently applicable to UIAbility with window components.

## Development Steps

1. Import the picker module.
2. Create an image-video file selection options instance.
3. Configure the selectable media file types and the maximum number of media files.
4. Create a PhotoViewPicker instance and call the [select](../../reference/MediaLibraryKit/cj-apis-file-photo_access_helper.md#func-selectphotoselectoptions-asynccallbackphotoselectresult) API to launch the gallery UI for file selection. After the selection succeeds, the [PhotoSelectResult](../../reference/MediaLibraryKit/cj-apis-file-photo_access_helper.md#class-photoselectresult) result set is returned through the callback.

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
                // After the selection succeeds, the PhotoSelectResult result set is returned.
                Hilog.info(0, "test", "select success, return PhotoSelectResult size: ${result.photoUris.size}")
            case None =>
                Hilog.error(0, "test", "select error: ${err.getOrThrow().code}")
        }
    })
}
```


The URIs returned by select have the read-only permission. The file data can be read based on the URIs in the result set. Note that the URI cannot be used directly to open the file in the picker callback; a global variable should be defined to save the URI, and the file can be opened when a button is clicked.

## Reading File Data with a Specified URI

After the UI returns from the gallery, call other functions through a button-like component and query the selected assets through [getAssets](../../reference/MediaLibraryKit/cj-apis-file-photo_access_helper.md#func-getassetsfetchoptions-1):

1. Create the query conditions and query the assets.
2. Traverse the result set to obtain the asset information, and use fileIo to open the file in read-only mode and read the data, closing the fd after reading.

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
