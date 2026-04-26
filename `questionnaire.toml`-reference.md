

# `android.root_project_name`

The **display name** for your app. More specifically, the value for `rootProject.name` in [settings.gradle](https://developer.android.com/build#groovy).

**Examples**: `My Application`, `私のアプリ`

## Allowed characters

- Must not contain any of the following characters: `/`, `\`, `:`, `<`, `>`, `"`, `?`, `*`, or `|`.
- Must not start or end with a period (`.`)
- Must not be empty.

_Source: Gradle's [NameValidator.java](https://github.com/gradle/gradle/blob/master/subprojects/core/src/main/java/org/gradle/util/internal/NameValidator.java) implementation._