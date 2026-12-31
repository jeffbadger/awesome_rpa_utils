# Child Windows

[Find a method](../../../CrossReference.md#windowutils-child--multi-window-enumeration) · [Exact signatures](../README.md#child--multi-window-enumeration) · [All pages](README.md)

Find the controls inside a window, such as a button or a text box.

**For every method on this page**

- All levels inside the parent are searched, not only its direct children.
- A search that finds nothing gives a zero handle (`IntPtr.Zero`) or an empty list. That is a normal result, not an error: check for it before you use the handle.
- `TryFindChildWindowByRegex` returns `true` or `false` and has a `message`. The other methods have **no message**.

**On this page:** [GetChildWindows](#getchildwindows) · [FindChildWindow](#findchildwindow) · [TryFindChildWindowByRegex](#tryfindchildwindowbyregex)

## GetChildWindows

Gets the handles of all windows and controls inside a window, on all levels.

**In:** hWndParent

**Out:** returns a list of handles, or an empty list. **No message.**

**Example.** The automation writes the class name of every control in a window to the console.

```csharp
foreach (var child in window.GetChildWindows(hWnd))
{
    Console.WriteLine(window.GetWindowClassName(child));
}
```

**Limits**

- **A zero `hWndParent` lists the top-level windows of all programs.** This is the only method that accepts zero. Zero is what a search returns when it found nothing, so check the parent first.
- **The list needs a Pega collection proxy and a loop**, which is more work on the design surface than one value. For one control, use [`FindChildWindow`](#findchildwindow). Use the list only when the automation really needs every control.

## FindChildWindow

Finds the first control inside a window with the given title or class name, or both.

**In:** hWndParent, title, className. Leave `title` or `className` empty to not look at it. `exactMatch` is optional: with `true` (the default) the whole text must be the same, also in upper and lower case. With `false` the text must contain what you give, and upper and lower case do not matter.

**Out:** returns the handle, or zero when nothing matches. **No message.**

**Example.** The automation finds the text box of Notepad by its class, and an OK button by its text and class.

```csharp
IntPtr editControl = window.FindChildWindow(hWnd, title: null, className: "Edit");
IntPtr okButton = window.FindChildWindow(hWnd, title: "OK", className: "Button");
```

**Limits**

- **It needs a valid parent, and a title or a class.** Without them it returns zero. It does not search the desktop for a zero parent: use [`FindWindowByTitle`](EnumerationAndLookup.md#findwindowbytitle) or [`TryFindWindowByRegex`](EnumerationAndLookup.md#tryfindwindowbyregex) to find a top-level window.
- Zero can also mean that the parent is closed. [`TryFindChildWindowByRegex`](#tryfindchildwindowbyregex) reports that in its `message`.
- An exact match cannot find a class name that changes on every run, such as the ones of WinForms. Use [`TryFindChildWindowByRegex`](#tryfindchildwindowbyregex) for them.
- For a busy window of the automation's own process, the search can use an older title that Windows stores: see the limits of [`GetWindowTitle`](StateAndGeometry.md#getwindowtitle-trygetwindowtitle).

## TryFindChildWindowByRegex

Finds the first control inside a window whose text or class name, or both, match a regular expression.

**In:** hWndParent, titlePattern, classNamePattern. Leave one of the patterns empty to not look at it. With both, a control must match both. `ignoreCase` is optional: with `true` (the default) upper and lower case do not matter.

**Out:** hWnd, the handle, or zero with `false`

**Example.** WinForms makes class names such as `WindowsForms10.BUTTON.app.0.141b42a_r14_ad1`. The end is
different on every run, so the exact match of `FindChildWindow` can never find it. Match the part that stays the same.

```csharp
if (window.TryFindChildWindowByRegex(hWnd, titlePattern: "^&?Submit$", classNamePattern: @"^WindowsForms10\.BUTTON\.",
        out IntPtr submit, out string message))
{
    // submit is the button's handle
}
else if (message != null)
{
    Logger.Error($"Could not search: {message}");   // stale parent handle, no or an invalid pattern, or a control that was skipped
}
```

**Limits**

- **`true` can come with text in `message`:** a control was found, but controls before it were skipped, and one of them could be the one that you want. **`false` with an empty `message` means not found**, and `false` with text means that the search could not run or did not compare every control.
- At least one of the two patterns is required.
- A parent handle that is not valid gives `false` with text in `message`. `FindChildWindow` is different: there it looks like "not found".
- **A pattern matches anywhere in the text.** Add `^` and `$` to match the whole text or class name.
- **A control whose text or class name takes longer than one second to match is skipped**, and the search goes on. The whole search stops after about 10 seconds, with `false` and a message. How to prevent that: see the limits of [`TryFindWindowByRegex`](EnumerationAndLookup.md#tryfindwindowbyregex).
- The first match wins, and it can be a hidden control. Check the result with [`IsWindowVisible`](StateAndGeometry.md#iswindowvisible).
- For a busy window of the automation's own process, the search can use an older title that Windows stores: see the limits of [`GetWindowTitle`](StateAndGeometry.md#getwindowtitle-trygetwindowtitle).
