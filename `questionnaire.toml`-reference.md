

# `android.root_project_name`

The value for `rootProject.name` in [settings.gradle](https://developer.android.com/build#groovy).

**Example**: `My Application`

## Allowed characters

Based on Gradle's [NameValidator.java](https://github.com/gradle/gradle/blob/master/subprojects/core/src/main/java/org/gradle/util/internal/NameValidator.java) implementation:

- Must not contain any of the following characters:
  Name             | Symbol
  -----------------|-------
  Slashes          | `/`, `\`
  Colons           | `:`
  Comparators      | `<`, `>`
  Quotation marks  | `"`
  Question marks   | `?`
  Asterisks        | `*`
  Pipes            | `|`
- Must not start or end with a period (.)
- Must not be empty.