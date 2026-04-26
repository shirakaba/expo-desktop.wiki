

## `android.root_project_name`

The **display name** for your app. More specifically, the value for `rootProject.name` in [settings.gradle](https://developer.android.com/build#groovy).

**Examples**: `My Application`, `私のアプリ`

> [!TIP]
> - Must not contain any of the following characters: `/` `\` `:` `<` `>` `"` `?` `*` or `|`.
> - Must not start or end with a period (`.`).
> - Must not be empty.
> 
> _Source: Gradle's [NameValidator.java](https://github.com/gradle/gradle/blob/master/subprojects/core/src/main/java/org/gradle/util/internal/NameValidator.java) implementation._

## `ios.bundle_identifier`

The **unique ID** for your app. More specifically, the value for the [PRODUCT_BUNDLE_IDENTIFIER](https://developer.apple.com/documentation/Xcode/build-settings-reference#Product-Bundle-Identifier) Xcode build variable, used to fill in the [CFBundleIdentifier](https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundleidentifier) [Info.plist](https://developer.apple.com/documentation/bundleresources/information-property-list) key.

**Examples**: `com.example.my-app`

> [!TIP]
> - Must contain only alphanumeric characters (A–Z, a–z, and 0–9), hyphens (-),
  and periods (.).
> - Source: Apple's [CFBundleIdentifier](https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundleidentifier) docs.