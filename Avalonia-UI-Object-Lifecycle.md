## Lifecycle Event Order
1. Constructor
2. `OnAttachedToLogicalTree`
3. `OnInitialized`
4. `OnDataContextBeginUpdate`
5. `OnDataContextChanged`
6. `OnDataContextEndUpdate`
7. `OnAttachedToVisualTree`
8. `OnApplyTemplate`
9. `OnLoaded`

## Lifecycle Diagram (part 1)
```mermaid
flowchart TD
    Start([Application Start]) --> Main["Program.Main<br/>━━━━━━━━━━━━━━<br/>✅ Platform compatibility<br/>checks<br/>✅ Early logging setup<br/>⚠️ NO Avalonia API calls yet<br/>⚠️ NO UI initialization"]
    
    Main --> BuildApp["Program.BuildAvaloniaApp<br/>━━━━━━━━━━━━━━<br/>✅ Configure AppBuilder<br/>✅ Register platform<br/>services<br/>✅ Setup DI container<br/>⚠️ NO business logic here"]
    
    BuildApp --> StartLifetime["StartWithClassic<br/>DesktopLifetime<br/>━━━━━━━━━━━━━━<br/>Framework starts<br/>App lifecycle"]
    
    StartLifetime --> AppInit
    
    subgraph AppLifecycle["AppLifecycle App.axaml.cs"]
        AppInit["App.Initialize<br/>OVERRIDE<br/>━━━━━━━━━━━━━━<br/>✅ Load XAML:<br/>AvaloniaXamlLoader.Load<br/>✅ Attach dev tools<br/>DEBUG only<br/>⚠️ NO service access yet<br/>⚠️ NO window creation yet"]
        
        AppInit --> AppFrameworkInit["App.OnFramework<br/>InitializationCompleted<br/>OVERRIDE<br/>━━━━━━━━━━━━━━<br/>✅ Build DI ServiceProvider<br/>✅ Setup global<br/>exception handlers<br/>✅ Create MainWindow<br/>instance<br/>✅ Set DataContext = VM<br/>✅ Assign to<br/>desktop.MainWindow<br/>✅ Hook<br/>desktop.ShutdownRequested<br/>⚠️ Window NOT visible yet"]
    end
    
    AppFrameworkInit --> WindowCtor
    
    subgraph WindowLifecycle[MainWindow.axaml.cs Lifecycle]
        WindowCtor["1. CONSTRUCTOR<br/>━━━━━━━━━━━━━━<br/>✅ InitializeComponent<br/>ONLY<br/>⚠️ NO control access yet<br/>⚠️ NO event handlers yet<br/>⚠️ Controls are NULL here"]
        
        WindowCtor --> AttachedLogical["2. OnAttachedToLogicalTree<br/>OVERRIDE<br/>━━━━━━━━━━━━━━<br/>✅ Control added to<br/>logical tree<br/>✅ DataContext available<br/>⚠️ Rarely overridden in practice<br/>⚠️ Controls still NULL"]
        
        AttachedLogical --> OnInit["3. OnInitialized OVERRIDE<br/>━━━━━━━━━━━━━━<br/>✅ XAML processed<br/>✅ Access to XAML<br/>properties<br/>⚠️ Rarely needed<br/>⚠️ Controls still NULL"]
        
        OnInit --> DCBegin["4. OnDataContext<br/>BeginUpdate<br/>━━━━━━━━━━━━━━<br/>⚠️ Rarely overridden"]
        
        DCBegin --> OnDataContextChanged["5. OnDataContext<br/>Changed<br/>OVERRIDE<br/>━━━━━━━━━━━━━━<br/>✅ Unsubscribe from old ViewModel<br/>✅ Subscribe to new ViewModel events<br/>✅ Bind ViewModel commands<br/>⚠️ Can fire multiple times"]
        
        OnDataContextChanged --> DCEnd["6. OnDataContext<br/>EndUpdate<br/>━━━━━━━━━━━━━━<br/>⚠️ Rarely overridden"]
        
        DCEnd --> AttachedTree["7. OnAttachedTo<br/>VisualTree<br/>OVERRIDE<br/>━━━━━━━━━━━━━━<br/>✅ Control NOW in<br/>visual tree<br/>⚠️ CRIT: Template NOT<br/>applied yet!<br/>⚠️ Controls from template<br/>NOT available!<br/>⚠️ DON'T wire event<br/>handlers here!<br/>🔴 Common mistake to<br/>wire events here"]
        
        AttachedTree --> ApplyTemplate["8. OnApplyTemplate<br/>OVERRIDE<br/>━━━━━━━━━━━━━━<br/>✅ Template NOW applied<br/>✅ Get template<br/>child controls<br/>✅ Cache control<br/>references<br/>✅ OPTION 1: Wire events<br/>here if needed early<br/>🎯 Example:<br/>Get editor<br/>control reference<br/>🎯 Can wire events<br/>using e.NameScope.Find"]
        
        ApplyTemplate --> Loaded["9. OnLoaded OVERRIDE ⭐<br/>BEST PLACE<br/>━━━━━━━━━━━━━━<br/>✅ Controls fully loaded<br/>and measured<br/>✅ Template applied and<br/>controls available<br/>✅ OPTION 2: Wire event<br/>handlers HERE SAFEST<br/>✅ Initialize heavy<br/>resources<br/>✅ Start async operations<br/>🎯 Example:<br/>Wire Editor.TextChanged<br/>🎯 Example:<br/>Wire Activated event<br/>🎯 Example:<br/>Initialize WebView<br/>🎯 Example:<br/>Load last opened file<br/>⚠️ Window still NOT visible"]
    end
    
    Loaded --> WindowOpened["Window.Opened<br/>EVENT<br/>━━━━━━━━━━━━━━<br/>✅ Window is NOW visible<br/>✅ Final UI adjustments<br/>✅ Focus initial control<br/>✅ Load window state<br/>🎯 Example:<br/>Focus editor<br/>🎯 Example:<br/>Restore window bounds<br/>⚠️ NO override exists - use event"]
    
    WindowOpened --> WindowActivated["Window.Activated EVENT<br/>━━━━━━━━━━━━━━<br/>✅ Window gained focus<br/>✅ Resume operations<br/>✅ Refresh time-sensitive<br/>data<br/>🎯 Example:<br/>Check file changes on disk<br/>🎯 Example:<br/>Resume auto-save<br/>⚠️ NO override exists,<br/>use event<br/>⚠️ Fires EVERY focus gain"]
    
    WindowActivated --> RuntimePhase["Continue to Part 2:<br/>Runtime Phase"]
    
    style Start fill:#d4edda,stroke:#28a745,stroke-width:3px
    style WindowCtor fill:#fff3cd,stroke:#856404,stroke-width:2px
    style AttachedLogical fill:#e7f3ff,stroke:#0066cc,stroke-width:2px
    style OnInit fill:#e7f3ff,stroke:#0066cc,stroke-width:2px
    style OnDataContextChanged fill:#e7f3ff,stroke:#0066cc,stroke-width:2px
    style AttachedTree fill:#ffe5e5,stroke:#cc0000,stroke-width:3px
    style ApplyTemplate fill:#fff8dc,stroke:#daa520,stroke-width:2px
    style Loaded fill:#c8e6c9,stroke:#2e7d32,stroke-width:3px
    style WindowOpened stroke:#6a1b9a,stroke-width:2px
    style WindowActivated fill:#ffecb3,stroke:#f57c00,stroke-width:2px
    style RuntimePhase fill:#90ee90,stroke:#006400,stroke-width:3px
