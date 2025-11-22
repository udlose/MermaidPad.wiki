# Avalonia Lifecycle Event Order

## Source of Information

**Primary Source:** code4ward.net - "Object Lifecycle" (July 15, 2024)
- URL: https://code4ward.net/blog/2024/07/15/object-lifecycle/
- Documented through actual testing and observation

**Supporting Sources:**
- GitHub Issue #7908: https://github.com/AvaloniaUI/Avalonia/issues/7908
- Avalonia API Documentation: https://api-docs.avaloniaui.net/

---

## Lifecycle Order (Complete)

### Startup/Initialization Phase

```
1. Constructor
2. OnAttachedToLogicalTree
3. OnInitialized
4. OnDataContextBeginUpdate
5. OnDataContextChanged
6. OnDataContextEndUpdate
7. OnAttachedToVisualTree
8. OnApplyTemplate
9. OnLoaded
```

---

## Event 1: Constructor

### When It Fires
- First thing that happens when the window/control is instantiated
- Before ANY Avalonia lifecycle methods

### What's Available
- NOTHING from Avalonia yet
- No controls (all NULL)
- No visual tree
- No logical tree
- No DataContext (will be set shortly after)

### Override Method
```csharp
public MainWindow()  // Constructor - not an override
{
    InitializeComponent();  // MUST be first line
}
```

### What to Do Here
✅ **DO:**
- Call `InitializeComponent()` as first line
- Resolve services from DI container
- Set `DataContext = viewModel`
- Initialize simple fields (non-UI)

❌ **DON'T:**
- Access any controls (they're NULL)
- Wire event handlers
- Initialize WebView or heavy resources
- Start async operations
- Access visual tree (doesn't exist yet)

### Example
```csharp
public sealed partial class MainWindow : Window
{
    private readonly MainViewModel _vm;
    private readonly ILogger<MainWindow> _logger;
    
    public MainWindow(MainViewModel viewModel, ILogger<MainWindow> logger)
    {
        InitializeComponent();  // ✅ First line always
        
        _vm = viewModel;        // ✅ Store dependencies
        _logger = logger;       // ✅ Store dependencies
        
        DataContext = _vm;      // ✅ Set DataContext
        
        // ❌ DON'T: Editor.TextChanged += Handler; (Editor is NULL!)
    }
}
```

---

## Event 2: OnAttachedToLogicalTree

### When It Fires
- After constructor
- When control is added to the logical tree
- BEFORE OnInitialized

### What's Available
- Logical tree is now available
- DataContext is available
- Parent controls are accessible via logical tree
- Controls from template are still NULL

### Override Method
```csharp
protected override void OnAttachedToLogicalTree(LogicalTreeAttachmentEventArgs e)
{
    base.OnAttachedToLogicalTree(e);  // ✅ Call base first
}
```

### What to Do Here
✅ **DO:**
- Access logical parent/children if needed
- Access DataContext (now available)
- Setup logical tree relationships

❌ **DON'T:**
- Access template child controls (still NULL)
- Wire event handlers to controls
- Access visual tree (not ready yet)

### When to Override
⚠️ **RARELY NEEDED** - Most applications don't need to override this. Only override if you need to:
- Respond to being added to logical tree
- Access logical parent hierarchy
- Setup logical tree-specific relationships

### Example
```csharp
protected override void OnAttachedToLogicalTree(LogicalTreeAttachmentEventArgs e)
{
    base.OnAttachedToLogicalTree(e);
    
    // ✅ Can access DataContext now
    var vm = DataContext as MainViewModel;
    
    // ✅ Can access logical parent
    var parentWindow = this.GetLogicalParent<Window>();
    
    // ❌ DON'T: Access Editor or other template controls (NULL!)
    
    _logger?.LogDebug("Attached to logical tree");
}
```

---

## Event 3: OnInitialized

### When It Fires
- After OnAttachedToLogicalTree
- After XAML has been fully processed
- BEFORE DataContext update events
- BEFORE OnAttachedToVisualTree

### What's Available
- XAML properties are set
- Properties set in XAML are now available
- DataContext is available
- Logical tree is available
- Template child controls are still NULL

### Override Method
```csharp
protected override void OnInitialized()
{
    base.OnInitialized();  // ✅ Call base first
}
```

### What to Do Here
✅ **DO:**
- Access properties set in XAML
- Initialize non-visual state
- Setup ViewModel bindings programmatically (if needed)
- Validate that required properties are set

❌ **DON'T:**
- Access template child controls (still NULL)
- Wire event handlers
- Initialize visual resources
- Start async operations

### When to Override
⚠️ **RARELY NEEDED** - Most applications don't need to override this. Only override if you need to:
- Access/validate XAML-set properties
- Initialize state based on XAML configuration
- Setup programmatic bindings

### Example
```csharp
protected override void OnInitialized()
{
    base.OnInitialized();
    
    // ✅ Can access XAML-set properties
    var title = Title;  // Set in XAML
    var width = Width;  // Set in XAML
    
    // ✅ Can validate configuration
    if (string.IsNullOrEmpty(Title))
    {
        throw new InvalidOperationException("Title must be set");
    }
    
    // ❌ DON'T: Access Editor or other template controls (NULL!)
    
    _logger?.LogDebug("Initialized");
}
```

---

## Event 4: OnDataContextBeginUpdate

### When It Fires
- After OnInitialized
- Just BEFORE DataContext is actually changed
- Part of the DataContext update cycle

### What's Available
- Everything from OnInitialized
- OLD DataContext is still available
- NEW DataContext is about to be set

### Override Method
```csharp
protected override void OnDataContextBeginUpdate()
{
    base.OnDataContextBeginUpdate();  // ✅ Call base first
}
```

### What to Do Here
✅ **DO:**
- Unsubscribe from OLD DataContext/ViewModel events
- Save state from old DataContext if needed
- Prepare for DataContext change

❌ **DON'T:**
- Access NEW DataContext (not set yet)
- Access template controls (still NULL)
- Wire event handlers

### When to Override
⚠️ **VERY RARELY NEEDED** - Almost never used in practice. Only override if you need:
- Fine-grained control over DataContext change cycle
- Complex cleanup before DataContext changes
- Custom ViewModel transition logic

### Example
```csharp
protected override void OnDataContextBeginUpdate()
{
    base.OnDataContextBeginUpdate();
    
    // ✅ Can unsubscribe from OLD DataContext
    if (DataContext is MainViewModel oldVm)
    {
        oldVm.DiagramUpdated -= OnDiagramUpdated;
    }
    
    _logger?.LogDebug("DataContext update beginning");
}
```

---

## Event 5: OnDataContextChanged

### When It Fires
- After OnDataContextBeginUpdate
- When DataContext property actually changes
- Can fire MULTIPLE TIMES if DataContext is reassigned
- BEFORE OnDataContextEndUpdate

### What's Available
- NEW DataContext is now set
- Logical tree available
- Template child controls still NULL

### Override Method
```csharp
protected override void OnDataContextChanged(EventArgs e)
{
    base.OnDataContextChanged(e);  // ✅ Call base first
}
```

### What to Do Here
✅ **DO:**
- Unsubscribe from old ViewModel events
- Subscribe to new ViewModel events
- Bind ViewModel commands to UI programmatically
- Update UI based on new ViewModel

❌ **DON'T:**
- Access template child controls (still NULL)
- Wire control event handlers
- Initialize visual resources

### When to Override
✅ **SOMETIMES USEFUL** - Override when you need to:
- Subscribe to ViewModel property changes
- Bind ViewModel commands manually
- React to ViewModel switching
- Setup ViewModel-specific behavior

⚠️ **IMPORTANT:** This can fire MULTIPLE times, so always unsubscribe from old ViewModel first!

### Example
```csharp
protected override void OnDataContextChanged(EventArgs e)
{
    base.OnDataContextChanged(e);
    
    // ✅ Unsubscribe from old ViewModel (if any)
    if (_previousViewModel != null)
    {
        _previousViewModel.DiagramUpdated -= OnDiagramUpdated;
        _previousViewModel.ErrorOccurred -= OnErrorOccurred;
    }
    
    // ✅ Subscribe to new ViewModel
    if (DataContext is MainViewModel newVm)
    {
        newVm.DiagramUpdated += OnDiagramUpdated;
        newVm.ErrorOccurred += OnErrorOccurred;
        _previousViewModel = newVm;
    }
    
    // ❌ DON'T: Access Editor or other template controls (NULL!)
    
    _logger?.LogDebug("DataContext changed");
}
```

---

## Event 6: OnDataContextEndUpdate

### When It Fires
- After OnDataContextChanged
- Completes the DataContext update cycle
- BEFORE OnAttachedToVisualTree

### What's Available
- NEW DataContext is fully set and stable
- Logical tree available
- Template child controls still NULL

### Override Method
```csharp
protected override void OnDataContextEndUpdate()
{
    base.OnDataContextEndUpdate();  // ✅ Call base first
}
```

### What to Do Here
✅ **DO:**
- Finalize DataContext-related initialization
- Perform actions that need stable DataContext
- Update state based on completed DataContext change

❌ **DON'T:**
- Access template child controls (still NULL)
- Wire control event handlers
- Initialize visual resources

### When to Override
⚠️ **VERY RARELY NEEDED** - Almost never used in practice. Only override if you need:
- Notification that DataContext update cycle is complete
- Actions that must occur after DataContext is stable
- Complex DataContext transition completion logic

### Example
```csharp
protected override void OnDataContextEndUpdate()
{
    base.OnDataContextEndUpdate();
    
    // ✅ DataContext is now stable
    if (DataContext is MainViewModel vm)
    {
        // Perform initialization that needs stable ViewModel
        vm.LoadInitialData();
    }
    
    _logger?.LogDebug("DataContext update complete");
}
```

---

## Event 7: OnAttachedToVisualTree

### When It Fires
- After OnDataContextEndUpdate
- When control is added to the visual tree
- **BEFORE OnApplyTemplate** ⚠️ THIS IS CRITICAL!
- BEFORE OnLoaded

### What's Available
- Control is now part of visual tree
- Visual parent is available
- DataContext is available
- **Template child controls are STILL NULL!** ⚠️

### Override Method
```csharp
protected override void OnAttachedToVisualTree(VisualTreeAttachmentEventArgs e)
{
    base.OnAttachedToVisualTree(e);  // ✅ Call base first
}
```

### What to Do Here
✅ **DO:**
- Access visual parent hierarchy
- Get TopLevel (Window)
- Setup visual tree relationships
- Initialize visual-tree-dependent state

❌ **DON'T:**
- Wire event handlers to template controls (they don't exist yet!)
- Access Editor or other controls from template
- Initialize controls that need template to be applied

### When to Override
⚠️ **SOMETIMES NEEDED** - Override when you need to:
- Access visual parent/ancestors
- Get TopLevel window reference
- Setup visual tree hierarchy
- Respond to being added to visual tree

⚠️ **CRITICAL MISTAKE:** Many developers try to wire event handlers here, but template controls aren't ready yet!

### Example
```csharp
protected override void OnAttachedToVisualTree(VisualTreeAttachmentEventArgs e)
{
    base.OnAttachedToVisualTree(e);
    
    // ✅ Can access visual parent
    var parentWindow = this.GetVisualParent<Window>();
    
    // ✅ Can get TopLevel
    var topLevel = TopLevel.GetTopLevel(this);
    
    // ❌ DON'T: Wire event handlers to template controls!
    // Editor.TextChanged += Handler;  // Editor is NULL!
    
    // ❌ DON'T: Access template controls
    // if (Editor != null) { ... }  // Editor is NULL!
    
    _logger?.LogDebug("Attached to visual tree");
}
```

---

## Event 8: OnApplyTemplate

### When It Fires
- After OnAttachedToVisualTree ✅
- When control template is being applied
- Template child controls are NOW being created
- BEFORE OnLoaded

### What's Available
- Template is NOW applied
- Template child controls are NOW available via e.NameScope
- Visual tree is available
- DataContext is available

### Override Method
```csharp
protected override void OnApplyTemplate(TemplateAppliedEventArgs e)
{
    base.OnApplyTemplate(e);  // ✅ Call base first
}
```

### What to Do Here
✅ **DO:**
- Get references to template child controls using `e.NameScope.Find<T>("Name")`
- Cache control references in private fields
- **OPTION 1: Wire event handlers here** (if you need early access)
- Verify required template controls exist
- Setup control-specific behavior

❌ **DON'T:**
- Initialize heavy resources yet (use OnLoaded)
- Start async operations yet (use OnLoaded)
- Assume layout is calculated (not yet)

### When to Override
✅ **FREQUENTLY USED** - Override when you need to:
- Get references to controls defined in template
- Wire event handlers to template controls (early access)
- Setup control-specific initialization
- Validate that required template controls exist

### Example
```csharp
protected override void OnApplyTemplate(TemplateAppliedEventArgs e)
{
    base.OnApplyTemplate(e);
    
    // ✅ NOW you can get template child controls
    var editor = e.NameScope.Find<TextEditor>("Editor");
    if (editor != null)
    {
        _editor = editor;  // Cache reference
        
        // ✅ OPTION 1: Wire events here (early access)
        editor.TextChanged += OnEditorTextChanged;
        editor.SelectionChanged += OnEditorSelectionChanged;
        
        _logger?.LogDebug("Editor control found and events wired");
    }
    else
    {
        _logger?.LogWarning("Editor control not found in template");
    }
    
    // ✅ Get other template controls
    var previewPanel = e.NameScope.Find<Panel>("PreviewPanel");
    if (previewPanel != null)
    {
        _previewPanel = previewPanel;
    }
}
```

---

## Event 9: OnLoaded

### When It Fires
- After OnApplyTemplate ✅
- After template is applied and controls are available
- After layout pass is complete
- Controls are fully loaded and measured
- **LAST lifecycle event before window becomes visible**

### What's Available
- ✅ Template is applied
- ✅ Template child controls exist and are available
- ✅ Layout has been calculated
- ✅ Visual tree is complete
- ✅ DataContext is available
- ⚠️ Window is still NOT visible yet (visible after Window.Opened event)

### Override Method
```csharp
protected override void OnLoaded(RoutedEventArgs e)
{
    base.OnLoaded(e);  // ✅ Call base first
}
```

### What to Do Here
✅ **DO:**
- **OPTION 2: Wire ALL event handlers here** (SAFEST!)
- Initialize heavy resources (WebView, databases, etc.)
- Start async operations
- Load initial data/files
- Setup timers or background workers
- Initialize services that need full UI ready

❌ **DON'T:**
- Expect window to be visible (not yet - happens in Window.Opened)
- Block the UI thread with long operations
- Forget to unsubscribe in OnUnloaded

### When to Override
✅ **MOST COMMONLY USED** - This is the SAFEST place for most initialization:
- Wiring event handlers (safest option)
- Initializing WebView
- Loading files
- Starting async operations
- Heavy resource initialization

### Example
```csharp
protected override void OnLoaded(RoutedEventArgs e)
{
    base.OnLoaded(e);
    
    // ✅ OPTION 2: Wire ALL event handlers here (SAFEST)
    if (_editor != null)
    {
        _editor.TextChanged += OnEditorTextChanged;
        _editor.SelectionChanged += OnEditorSelectionChanged;
    }
    
    // ✅ Wire Window events
    Activated += OnWindowActivated;
    Deactivated += OnWindowDeactivated;
    ActualThemeVariantChanged += OnThemeChanged;
    
    // ✅ Initialize syntax highlighting
    _syntaxHighlightingService?.ApplyHighlighting(_editor);
    
    // ✅ Initialize WebView (heavy operation)
    InitializeWebViewAsync().SafeFireAndForget(_logger);
    
    // ✅ Load last opened file
    LoadLastOpenedFileAsync().SafeFireAndForget(_logger);
    
    _logger?.LogInformation("Window loaded and initialized");
}
```

---

## Summary: Which Events to Override

### ALWAYS Override These ✅

| Event | When to Use | Purpose |
|-------|-------------|---------|
| **OnLoaded** | ⭐ MOST IMPORTANT | Wire event handlers (safest), initialize resources, load data |
| **OnUnloaded** | ⭐ CRITICAL | Unsubscribe ALL event handlers (prevents memory leaks!) |

### Sometimes Override These 🟡

| Event | When to Use | Purpose |
|-------|-------------|---------|
| **OnApplyTemplate** | Get template controls | Get control references, wire events early if needed |
| **OnDataContextChanged** | ViewModel binding | Subscribe to ViewModel events, setup ViewModel-specific logic |
| **OnAttachedToVisualTree** | Visual tree access | Access visual parent, get TopLevel |

### Rarely Override These ⚠️

| Event | When to Use | Purpose |
|-------|-------------|---------|
| **OnInitialized** | XAML validation | Access/validate XAML-set properties |
| **OnAttachedToLogicalTree** | Logical tree access | Access logical parent hierarchy |
| **OnDataContextBeginUpdate** | DataContext transition | Complex cleanup before DataContext changes |
| **OnDataContextEndUpdate** | DataContext completion | Actions after DataContext is stable |

---

## For MermaidPad: Recommended Pattern

Based on this complete lifecycle understanding, here's the recommended pattern:

```csharp
public sealed partial class MainWindow : Window
{
    private readonly MainViewModel _vm;
    private readonly ILogger<MainWindow> _logger;
    private TextEditor? _editor;
    
    // 1. Constructor
    public MainWindow(MainViewModel viewModel, ILogger<MainWindow> logger)
    {
        InitializeComponent();
        _vm = viewModel;
        _logger = logger;
        DataContext = _vm;
        // DON'T wire events here
    }
    
    // 2-6. Skip OnAttachedToLogicalTree, OnInitialized, DataContext events
    // (Not needed for typical applications)
    
    // 7. Skip OnAttachedToVisualTree
    // (Template not applied yet, controls NULL)
    
    // 8. OnApplyTemplate - Get control references
    protected override void OnApplyTemplate(TemplateAppliedEventArgs e)
    {
        base.OnApplyTemplate(e);
        
        // ✅ Get control references
        _editor = e.NameScope.Find<TextEditor>("Editor");
    }
    
    // 9. OnLoaded - ⭐ WIRE EVERYTHING HERE
    protected override void OnLoaded(RoutedEventArgs e)
    {
        base.OnLoaded(e);
        
        // ✅ Wire ALL event handlers
        if (_editor != null)
        {
            _editor.TextChanged += OnEditorTextChanged;
        }
        
        Activated += OnWindowActivated;
        ActualThemeVariantChanged += OnThemeChanged;
        
        // ✅ Initialize heavy resources
        await InitializeWebViewAsync();
    }
    
    // Shutdown: OnUnloaded - ⭐ UNWIRE EVERYTHING
    protected override void OnUnloaded(RoutedEventArgs e)
    {
        base.OnUnloaded(e);
        
        // ✅ Unwire ALL event handlers
        if (_editor != null)
        {
            _editor.TextChanged -= OnEditorTextChanged;
        }
        
        Activated -= OnWindowActivated;
        ActualThemeVariantChanged -= OnThemeChanged;
    }
}
```

---

## Sources Cited

1. **code4ward.net** - Complete lifecycle order (July 15, 2024)
   - https://code4ward.net/blog/2024/07/15/object-lifecycle/

2. **GitHub Issue #7908** - OnAttachedToVisualTree timing
   - https://github.com/AvaloniaUI/Avalonia/issues/7908

3. **Avalonia API Documentation**
   - https://api-docs.avaloniaui.net/
