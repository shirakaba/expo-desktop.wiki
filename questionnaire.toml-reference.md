# Base-level properties

## `expoot_schema_version`

The version of the `questionnaire.toml` schema. So far, always `1`.

**Example**: `1`

## `react_native_version`

The **minor version of React Native** to align on (the React Native macOS and React Native Windows teams recommend to use a common version to avoid issues with things like an incompatible version of Metro getting picked up by your CLI when building).

**Example**: `"0.81"`

## `project_name`

A filesafe name, used for naming files (but also referred to in config files).

**Example**: `"MyApp123"`

> [!TIP]
> - Must be alphanumeric.
> 
> _Source: The React Native Windows CLI [enforces](https://github.com/microsoft/react-native-windows/blob/ea0dd896aa971eae765c50c0f6963e5cefba2237/packages/%40react-native-windows/cli/src/utils/nameHelpers.ts#L14) this for Windows; the Expo CLI [sanitises](https://github.com/expo/expo/blob/f8aecfa9599a44bf39308147ecc012001a8a3eac/packages/%40expo/config-plugins/src/ios/utils/Xcodeproj.ts#L65-L70) as such for iOS, etc._

# `android`

## `android.root_project_name`

The **display name** for your app. More specifically, the value for `rootProject.name` in [settings.gradle](https://developer.android.com/build#groovy).

**Examples**: `"My Application"`, `"俺のアプリ"`

> [!TIP]
> - Must not contain any of the following characters: `/` `\` `:` `<` `>` `"` `?` `*` or `|`.
> - Must not start or end with a period (`.`).
> - Must not be empty.
> 
> _Source: Gradle's [NameValidator.java](https://github.com/gradle/gradle/blob/master/subprojects/core/src/main/java/org/gradle/util/internal/NameValidator.java) implementation._

## `android.application_id`

The **application id** for your Android app on the Play Store. More specifically, the value for [android.defaultConfig.applicationId](https://developer.android.com/build/configure-app-module#set-application-id) in [app/build.gradle](https://developer.android.com/build/configure-app-module). Conventionally, this is [recommended](https://developer.android.com/build/configure-app-module#set-application-id) to be kept the same as the package namespace (see `android.namespace`).

**Examples**: `"com.example.my_app"`

> [!TIP]
> - Must have at least two segments (one or more dots).
> - Each segment must start with a letter.
> - All characters must be alphanumeric or an underscore `[a-zA-Z0-9_]`.
> 
> _Source: The Android [application ID](https://developer.android.com/build/configure-app-module#set-application-id) docs._


## `android.namespace`

The **package namespace** for your app. More specifically, the value for [android.namespace](https://developer.android.com/build/configure-app-module#change_the_package_name) in [app/build.gradle](https://developer.android.com/build/configure-app-module). Conventionally, this is [recommended](https://developer.android.com/build/configure-app-module#set-application-id) to be kept the same as the application ID (see `android.application_id`).

**Examples**: `"com.example.my_app"`

> [!TIP]
> Same validation rules as `android.application_id` above.


# `ios`

## `ios.bundle_identifier`

The **unique ID** for your app. More specifically, the value for the [PRODUCT_BUNDLE_IDENTIFIER](https://developer.apple.com/documentation/Xcode/build-settings-reference#Product-Bundle-Identifier) Xcode build variable, used to fill in the [CFBundleIdentifier](https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundleidentifier) [Info.plist](https://developer.apple.com/documentation/bundleresources/information-property-list) key.

**Examples**: `"com.example.my-app"`

> [!TIP]
> - Must contain only alphanumeric characters (`A–Z`, `a–z`, and `0–9`), hyphens (`-`), and periods (`.`).
> - Must match `macos.bundle_identifier` if you intend to publish to the same App Store product page.
> 
> _Source: Apple's [CFBundleIdentifier](https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundleidentifier) docs._

## `ios.bundle_display_name`

The **display name** for your app. More specifically, the value used to fill in the [CFBundleDisplayName](https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundledisplayname) [Info.plist](https://developer.apple.com/documentation/bundleresources/information-property-list) key.

**Examples**: `"My Application"`, `"俺のアプリ"`

> [!TIP]
> It is undocumented which characters are valid for this property.

# `macos`


## `macos.bundle_identifier`

The **unique ID** for your app. More specifically, the value for the [PRODUCT_BUNDLE_IDENTIFIER](https://developer.apple.com/documentation/Xcode/build-settings-reference#Product-Bundle-Identifier) Xcode build variable, used to fill in the [CFBundleIdentifier](https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundleidentifier) [Info.plist](https://developer.apple.com/documentation/bundleresources/information-property-list) key.

**Example**: `"com.example.my-app"`

> [!TIP]
> - Must contain only alphanumeric characters (`A–Z`, `a–z`, and `0–9`), hyphens (`-`), and periods (`.`).
> - Must match `ios.bundle_identifier` if you intend to publish to the same App Store product page.
> 
> _Source: Apple's [CFBundleIdentifier](https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundleidentifier) docs._

## `macos.bundle_display_name`

The **display name** for your app. More specifically, the value used to fill in the [CFBundleDisplayName](https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundledisplayname) [Info.plist](https://developer.apple.com/documentation/bundleresources/information-property-list) key.

**Examples**: `"My Application"`, `"俺のアプリ"`

> [!TIP]
> It is undocumented which characters are valid for this property.

# `windows`

## `windows.namespace`

The **namespace** to use for both WinRT and C++ purposes (e.g. in `App.idl` and `App.h`).

**Examples:** `com.example.myapp` (this is [converted](https://github.com/microsoft/react-native-windows/blob/ea0dd896aa971eae765c50c0f6963e5cefba2237/vnext/templates/cpp-app/template.config.js#L29-L42) to `com::example::myapp` for C++).

> [!TIP]
> This must be [dot-separated alphanumeric](https://github.com/microsoft/react-native-windows/blob/ea0dd896aa971eae765c50c0f6963e5cefba2237/packages/%40react-native-windows/cli/src/utils/nameHelpers.ts#L28).


## `windows.project_name`

The `ProjectName` value in the `example.vcxproj` file.

> [!TIP]
> This must be [alphanumeric](https://github.com/microsoft/react-native-windows/blob/ea0dd896aa971eae765c50c0f6963e5cefba2237/packages/%40react-native-windows/cli/src/utils/nameHelpers.ts#L14).


## `windows.display_name`

The **display name** for your app. More specifically, the `Properties.DisplayName` value (and `uap:VisualElements` `DisplayName` value, if applicable) in the `Package.appxmanifest`.

**Examples**: `"My Application"`, `"俺のアプリ"`

> [!TIP]
> - For localised display names, a string beginning with "ms-resource:", followed by 1-256 of any character.
> - For non-localised display names, a string between 1-256 characters that has no leading nor trailing whitespace.
> - You should also avoid using the pipe (`|`) character or the substring "all", as these are both disallowed by the Windows firewall.
> 
> _Source: [AppxManifestTypes.xsd](https://github.com/microsoft/msix-packaging/blob/efeb9dad695a200c2beaddcba54a52c8320bd135/resources/AppxPackaging/Manifest/Schema/2015/AppxManifestTypes.xsd#L49-L57) and the UAP manifest [schema](https://learn.microsoft.com/en-us/uwp/schemas/appxpackage/uapmanifestschema/element-displayname)._

## `windows.publisher_display_name`

The `Properties.PublisherDisplayName` value in the `Package.appxmanifest`.

> [!TIP]
> Follows the same validation rules as `windows.display_name`, documented above.

## `windows.root_namespace`

The `RootNamespace` value in the `example.vcxproj` file.

_TODO: Check if this should be shared with `namespace` for simplicity_

## `windows.entry_point_project_unique_name`

The `EntryPointProjectUniqueName` value in the `example.Package.wapproj` file.