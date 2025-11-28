> [!Important]
> I've experienced an interesting quirk with Avalonia UI's File Picker. Avalonia's `IStorageProvider` file/folder pickers require execution within a valid > UI `SynchronizationContext`. Even when code executes on the main thread, the absence of `SynchronizationContext` causes pickers to silently fail or hang > indefinitely without showing dialogs. There are a few cases where code can run on the Main Thread but does not have a `SynchronizationContext`.

References:
- [`IStorageProvider.OpenFilePickerAsync` randomly not showing the dialog](https://github.com/AvaloniaUI/Avalonia/discussions/13484)
- [`StorageProvider.OpenFolderPickerAsync` blocks UI](https://github.com/AvaloniaUI/Avalonia/discussions/15775)
- [Async Main() causes picker failures - STA thread requirement](https://github.com/AvaloniaUI/Avalonia/issues/15806)

### Solution
Wrap all picker calls in `Dispatcher.UIThread.InvokeAsync()` to ensure proper context. This is defensive programming against any calls to `ConfigureAwait(false)` in the call chain removing the context. I've added this technique as proactive protection in case any future calls to `ConfigureAwait(false)` are placed in the call chain.
