# RareSpawns Compiler Settings
#### ⚠️Only modify these if you understand the implications.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Overview](#overview)
- [Practical tips](#practical-tips)
- [Editing & usage tips](#editing--usage-tips)
- [Common scenarios](#common-scenarios)
- [Troubleshooting](#troubleshooting)

</details>

## Overview
- Purpose: Advanced, low-level options for RareSpawns (features for power-user configuration and runtime extension).
- Warning: The file itself warns that settings are "for advanced settings only" — do not edit unless you know what you're doing.

```yaml
#########
#
# This is for advanced settings only, is you aren't familiar with
# some of the things in this file, please refrain from touching anything.
#
#########

# While this setting is marked false, everything else is not in use.
i-understand: false

# Ability/Power Compiler
compiler:
 # Add jars to the compiler, in order to use their classes/methods.
 # Looks for jars in ../plugins/
 classpath:
  - 'RareSpawns-1.0.0.202.jar' # Example - ../plugins/RareSpawns-1.0.0.202.jar
  - 'RareSpawns/extension/CoolPlugin.jar' # Example in sub-folders - ../plugins/RareSpawns/extension/CoolPlugin.jar
```

| Key | Type | Default / Example | Description |
|---|---:|---|---|
| i-understand | boolean | false | Master safety switch. When false, advanced settings are ignored. Set to true only if you understand the advanced options. |
| compiler.classpath | list(string) | `- 'RareSpawns-1.0.0.202.jar'`<br> `- 'RareSpawns/extension/CoolPlugin.jar'` | JAR file paths (relative to the server's plugins directory) to add to the compiler classpath so custom ability code can reference their classes. Order matters. |

## Practical tips:
- Paths resolve relative to the server plugins directory (../plugins/). Use forward slashes for subfolders.
- Only list JARs you trust; adding arbitrary JARs can produce classpath conflicts or security issues.
- Always set i-understand: true only after backing up the config and verifying changes. Restart or reload the plugin/server to apply.
- If you encounter class-loading errors, remove recent classpath entries and verify JAR compatibility with your Java/server version.

## Editing & usage tips
- Always set i-understand: true only after verifying your changes and backing up the file.
- When adding classpath entries:
  - Ensure the referenced JARs exist in the plugins directory (or subfolders) and have correct filenames.
  - Use forward slashes for subfolder paths (as in the example).
- Restart or reload the plugin/server after changes if the plugin does not automatically pick them up.
- If you run into class-loading errors, remove recent classpath entries and verify JAR compatibility with the server's Java version and plugin.

## Common scenarios
- Enabling custom abilities from another plugin:
  - Set i-understand: true
  - Add that plugin's JAR (relative path) under compiler.classpath
  - Restart server
- Debugging classpath problems:
  - Temporarily enable logging for the plugin (if supported) and check server logs for ClassNotFoundException or NoClassDefFoundError.

## Troubleshooting
- Nothing changed after editing:
  - Confirm i-understand is true.
  - Confirm the file is saved and YAML indentation is preserved.
  - Restart or reload the server/plugin.
- Compiler classpath entries not found:
  - Verify relative paths and file names under the server's plugins directory.
  - Ensure the server process has read permissions for the JAR files.
