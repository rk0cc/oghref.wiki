OgHref started to offer testing libararies since `3.3.0` in `oghref_model` and `4.0.0` in `oghref_builder` which enables developers to simulate expected behaviours of fetching HTML content in isolated environments. In this page, it covers complete turorials from setup a `MockOgHrefClient` for `MetaFetchTester` to writing test codes in `test` directory.

## Customize content for `MockOgHrefClient`

> [!NOTE]  
> This fragment is designed for developers who prefer using custom content.

Familiarizing which URL will be "responded" expectedly is the most critical steps when executing testes that the outcome should be unchanged unless any modification made by developers. Therefore, a client which emulating access behaviours of HTTP(S) is required.

`MockOgHrefClient` is a client which has same bahaviours as `MockClient` but simplified configuration of handling responded content which fulfilled requirements of `MetaFetch`. It's constructor provided two parameters namely `contentLinker` for mapping content from corresponded `Uri` and `contentType` for identify catrgory of incoming response's content type.

For the content in `contentLinker`, it typically is a string with HTML format that it is ideal that declared as dedicated variable with multiline notation which contains actual HTML format:

```dart
/* 
    The content is declared as string with multiline notation 
    which preferred to assigned as variable first for better
    readability.
*/
const String  = r"""<!DOCTYPE html>
<html>
    <!--Head and body of HTML files-->
</html>
"""
```

Then, define a function which returns new instance of `MockOgHrefClient` with mapped content which will be used when [attaching instance](#using-customized-contents):

```dart
MockOgHrefClient createCustomMockClient() {
    final Map<Uri, String> linker = {
        Uri.parse("https://example.com"): sampleContent
    };

    return MockOgHrefClient(linker);
}
```

## Attach instance

There are two options to attach instance which is using sample from [this repository](https://github.com/rk0cc/oghref/tree/main/model/sample) or using [custom content](#customize-content-for-mockoghrefclient).

### Using sample contents

Simply assign `MetaFetch.forTest()` to `MetaFetch.instance`:

```dart
MetaFetch.instance = MetaFetch.forTest();
```

### Using customized contents

> [!IMPORTANT]  
> This section's example codes is reusing from [custom content](#customize-content-for-mockoghrefclient). Please visit this section first before attaching instance.

Assign `MetaFetchTester` with a function for constructing `MockOgHrefClient` as a parameter of the tester's constructor into `MetaFetch.instance`:

```dart
MetaFetch.instance = MetaFetchTester(createCustomMockClient);
```
