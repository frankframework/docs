---
sidebar_position: 2
---

# How to use the FileSender

`org.frankframework.larva.FileSender` is a Larva test sender (`IConfigurable`, `FrankElement`) used in scenario property files to write test messages to disk, wait for consumers to pick up/delete files, manage directories, or run an Ant build script.

> **Note:** Unlike `LocalFileSystemSender`, this class is a dedicated Larva utility (`org.frankframework.larva.FileSender`) with its own setters and behavior—such as polling for file deletion after writing.

---

## Configuration Properties

Larva maps `<adapter-key>.<setter-name>` (with the first letter of the setter lowercased) to the setter methods on `FileSender`.

| Property Suffix | Type | Default | Required | Behavior |
| :--- | :--- | :--- | :--- | :--- |
| `filename` | `String` | — | Yes | Resolved in `configure()`: checks the test classpath first (`ClassLoaderUtils.getResourceURL`), then treats it as a `File` and throws `ConfigurationException("relative path provided")` if not absolute. |
| `encoding` | `String` | `UTF-8` | No | Character encoding passed to `message.asInputStream(encoding)` when writing a file. |
| `overwrite` | `boolean` | `false` | No | When `false` (in file-write mode) and `filename` already exists, `sendMessage` throws `SenderException`. |
| `checkDelete` | `boolean` | `true` | No | After writing a file (in normal write mode), polls every `interval` ms up to `timeout` ms until the file no longer exists; throws `TimeoutException` if still present. |
| `timeout` | `long` | `3000` | No | Maximum time (in milliseconds) to wait for file deletion when `checkDelete=true`. |
| `interval` | `long` | `100` | No | Poll interval (in milliseconds) between file-existence checks when `checkDelete=true`. |
| `createPath` | `boolean` | `false` | No | When `true`, creates directories at `filename` (`Files.createDirectories`) instead of writing a file; throws `SenderException` if `filename` already exists. |
| `deletePath` | `boolean` | `false` | No | When `true` and `filename` exists, runs `recursiveDelete` on `filename` instead of writing a file. *(Takes precedence over `createPath` and normal file writing.)* |
| `runAnt` | `boolean` | `false` | No | When `true`, parses `filename` as an Apache Ant build file, injects `AppConstants` as Ant properties, and executes the default target instead of writing a file. |

---

## Basic Setup Examples

### 1. Write a File and Wait for Consumption (`checkDelete=true`)

Use this pattern when a listener or adapter polls a drop folder, reads the file, and deletes it:

```properties
scenario.description = Write payload to input folder and wait for processing

adapter.outFile.className = org.frankframework.larva.FileSender
adapter.outFile.filename = /opt/frank/testtool/service/testInFolder/in.json
adapter.outFile.encoding = UTF-8
adapter.outFile.overwrite = true
adapter.outFile.checkDelete = true
adapter.outFile.timeout = 5000
adapter.outFile.interval = 200

step1.adapter.outFile.write = in.json
```

### 2. Write a File Without Waiting for Deletion (`checkDelete=false`)

If nothing deletes the file automatically during the test step, disable `checkDelete` so `sendMessage` does not time out:

```properties
adapter.outFile.className = org.frankframework.larva.FileSender
adapter.outFile.filename = /opt/frank/testtool/service/testInFolder/in.json
adapter.outFile.overwrite = true
adapter.outFile.checkDelete = false

step1.adapter.outFile.write = in.json
```

### 3. Directory Setup and Cleanup (`createPath` / `deletePath`)

Because `FileSender` only supports one mode per sender instance (`runAnt`, `deletePath`, `createPath`, or normal file write), define separate sender entries if you need both cleanup and creation in a scenario:

```properties
adapter.cleanDir.className = org.frankframework.larva.FileSender
adapter.cleanDir.filename = /opt/frank/testtool/service/testInFolder
adapter.cleanDir.deletePath = true

adapter.initDir.className = org.frankframework.larva.FileSender
adapter.initDir.filename = /opt/frank/testtool/service/testInFolder
adapter.initDir.createPath = true
```

### 4. Run an Ant Script (`runAnt=true`)

```properties
adapter.antRunner.className = org.frankframework.larva.FileSender
adapter.antRunner.filename = /opt/frank/testtool/service/build.xml
adapter.antRunner.runAnt = true
```

---

### Key Behavior & Gotchas

* **How `filename` is located:** Larva first looks for `filename` inside the test classpath (the folders and resources bundled with your test suite, such as scenario resource directories). If it does not find a match there, it treats `filename` as a path on disk and requires an **absolute** path (starting with `/` on Linux/macOS or a drive letter like `C:\` on Windows). A relative path outside the classpath will fail startup.
* **Automatic parent folders when writing files:** In normal file-writing mode, if the parent folder of the target file does not exist yet, the sender creates the missing folders automatically before writing the file.
* **Existing files fail unless `overwrite=true`:** By default (`overwrite=false`), if the target file is already on disk, the step fails with an error instead of replacing it.
* **Waits for the file to disappear by default (`checkDelete=true`):** After writing a file in normal mode, the sender keeps checking every `interval` (default `100` ms) until `timeout` (default `3000` ms) is reached, expecting another process (like a listener or adapter) to pick up and delete the file. If the file is still there when the timer runs out, the step times out.
* **Only one action runs per sender:** Each `FileSender` instance runs **one** mode per call—either running an Ant script, deleting a path, creating a path, or writing a file. If you set `deletePath=true` or `runAnt=true`, it will not write a message file.