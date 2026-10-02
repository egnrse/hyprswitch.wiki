Some examples of what CSS is possible with hyprswitch. Also see the [GDK4 CSS Overview](https://docs.gtk.org/gtk4/css-overview.html) and the [GDK4 CSS Properties](https://docs.gtk.org/gtk4/css-properties.html).

### Custom CSS Variables
```css
:root {
    --border-color: rgba(90, 90, 120, 0.4);
    --border-color-active: rgba(239, 9, 9, 0.9);
    --bg-color: rgba(20, 20, 20, 1);
    --bg-color-hover: rgba(40, 40, 50, 1);
    --index-border-color: rgba(20, 170, 170, 0.7);
    --border-radius: 12px;
    --border-size: 3px;
}
```

### Custom CSS Classes
Those are most of the used CSS Classes for hyprswitch. For a list of all the available properties look at the [GDK4 CSS Properties](https://docs.gtk.org/gtk4/css-properties.html) documentation.
```css
/* Universal Selector */
* {
    font-family: "DejaVu Sans"
}
```

```css
/* popup per monitor (small border on the very outside) */
.monitor {
    background: rgba(10,6,14,0.733);
    border: 2px solid #350F3F;
}
.monitor_active {
}
```

```css
/* within each monitor, all open workspaces (includes WS-Number and Clients) */
.workspace {
    font-size: 25px;
    background-color: rgba(53,15,63,0.733);
}
.workspace:hover {
    opacity: 1;
    background-color: #35C1E7;
}
.workspace_active {
    border: 2px solid #C1334A;
    background-color: #350F3F;
}
.workspace_active label {
    color: #35C1E7;
}
.workspace_active:hover label {
    color: #FCD4F6;
}
.workspace_special {
    border: 2px solid #77DD77;
}
```

```css
/* running (GUI) programs grouped by workspace (includes title and icon) */
.client {
    font-size: 15px;
    background: #1C6579;
    border: 1px solid #1C6579;
    margin: 1px;
}
.client label {
    margin-top: 3px;
}
.client:hover {
    font-weight: bold;
    background-color: #350F3F;
}
.client:hover label {
    color: #35C1E7;
    transition-property: none;
}
.client_active {
    border: 2px solid #C1334A;
    background-color: #1C6579;
}
.client-image {
    background: rgba(17,17,27,0.733);
}
```

```css
/* a index number unique to eater clients or workspaces */
.index {
    background: #FCD4F6;
    color: #35C1E7;
	border: 2px solid #1C6579;
}
```

### Example Advanced CSS features
```css
@define-color Alert #C1334A;
:root {
    --border-size-active: 2px;
}
.client {
    border: var(--border-size-active) solid @Alert;
}
```

