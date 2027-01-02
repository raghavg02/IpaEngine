# Recording logs of an app

**Record logs** writes down what one iOS app asks of iOS and what it prints, while you repeat a problem.
Use it to report an app that shows a white screen, closes by itself, or has a button that does nothing.

## Record and share

1. On IpaEngine's home screen, tap **⋮** next to the app, then **Record logs**.
2. Tap **Record**. iOS restarts and the app opens.
3. Repeat the problem.
4. Go back to IpaEngine and tap **Stop and share**. iOS stops, and the logs go into a ZIP file.
5. Read the note about personal data, tap **Share**, and choose where to send it.

The home screen shows a card while an app is recorded. The recording stays on, also when iOS starts again,
until you tap **Stop and share** or **Discard**. Discard deletes what was recorded, and so does uninstalling the app.

For a report, open an [issue](https://github.com/Ma7moud3ly/IpaEngine/issues/new/choose), say what you did and at what
time the problem came, and attach the ZIP.

**Settings > Share logs** makes the same ZIP at any time. Without a recording it has only the short log.

## Personal data

A recorded log can hold:

- names of files and folders the app uses
- what the app prints, which can include account names or addresses
- the first bytes of what it saves, sends, or exchanges with iOS

Nothing is sent by itself: the log stays on the phone until you share it. An attachment to a GitHub issue is
public.

## What is in the ZIP

| File | What it has |
|---|---|
| `device.txt` | The phone, Android, IpaEngine's version, the recorded app, and the sizes of the files |
| `ikernel.log` | What iOS's programs report; for the recorded app, every request |
| `ipa-board.log` | Opening the app: its start, first picture, retries, turning, iOS's questions |
| `store.log`, `store-fetch.log` | The parts of iOS that were downloaded, and errors |
| `gpu-host.log`, `gpu-probe.log` | Graphics |
| `logcat.txt` | IpaEngine's own Android messages |
| `crash/` | iOS's crash reports |
| `ikernel.previous.log` | The end of the log of iOS's start before this one |

Files that do not exist are left out.

## Reading `ikernel.log`

A number in brackets is the thread that made the request; `= errno` means that it failed.

| Line | Meaning |
|---|---|
| `writev fd 2: Something went wrong` | A message the app printed, on the error output (`fd 2`) or the standard output (`fd 1`). `NSLog`'s come as `writev`. Long messages are cut (`write` at 200 characters, `writev` at 600), a `write` of 1,024 or more is not shown, and letters outside English show as dots |
| `path /private/var/… -> …` | A file the app looked for, and where it is on the phone |
| `open … -> 23` | A file it opened |
| `[685] openat(…) = errno 0x2` | A request that failed. `0x2`: there is no such file; `0x3c`: a wait ended without an answer, which is often normal |
| `rcv id … size …` | A message from another program of iOS, with its first 96 bytes |

To see only the app's messages:

```sh
grep -aE "writev? fd [12]:" ikernel.log
```

## How it works

`RecordLog.java` keeps the app that is recorded. When iOS starts, `Kernel.java` adds options to `ikernel`:

| Option | What it does |
|---|---|
| `--log trap,path` | Logs each request to iOS with its result, and each file path |
| `--only APP,EXTENSION` | Only for the app's program and its extensions', by the names in their `Info.plist` |
| `--guest-env OS_ACTIVITY_DT_MODE=1` | Has iOS's `os_log` write to the standard error output, which the log has |

- **Names:** programs with the same name are recorded together. Most Flutter apps are called `Runner`.
- **Size:** the log keeps its first 16 MB and at least its last 32 MB. `ikernel` turns what is between into a hole
  in the file (`kernel/log.cpp`), so it takes about 55 MB at most. The ZIP has both parts and says what is missing.
- **Growth:** a Compose app on a Poco X3 NFC wrote about 1 MB while it opened, 15 KB a second at rest, and
  2 MB for eight scrolls.
