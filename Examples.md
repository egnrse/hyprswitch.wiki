> [!NOTE]
> The GUI needs a daemon running in the background. You can either managed it through [systemd](#daemon-systemd-managed) (recommended) or start it using [hyprland](https://wiki.hypr.land/configuring/core/autostart/).

The following code blocks belong into your [hyprland config](https://wiki.hypr.land/Configuring/). Modify the variables to use the keys you prefer.

## GUI

**Simple**: Press `SUPER` + `TAB` to open the GUI, use mouse to click on window or press `1` / `2` / ... to switch to index.

```lua
-- alternatively use the system service, see 'Daemon' below
hl.on("hyprland.start", function ()
	hl.exec_cmd("hyprswitch init --show-title --size-factor 5.5 --workspaces-per-row 5")
end)

local key = "TAB"
local mod = "SUPER"
hl.bind(mod .. " + " .. key, hl.dsp.exec_cmd("hyprswitch gui --mod-key " .. mod .. " --key " .. key))
```



<details>
<summary>pre 5.0.0 examples</summary>

**Simple**: Press `super` + `$key(tab)` to open the GUI, use mouse to click on window or press `1` / `2` / ... to switch to index.

```ini
exec-once = hyprswitch init --show-title --size-factor 5.5 --workspaces-per-row 5 &

$key = tab
$mod = super
bind = $mod , $key, exec, hyprswitch gui --mod-key $mod --key $key --max-switch-offset 9 --hide-active-window-border
```

**Simple Arrow keys**: Press `super` + `$key(tab)` to open the GUI, or press `1` / `2` / ... or arrow keys to change selected window, `return` to switch.

```ini
exec-once = hyprswitch init --show-title --size-factor 5.5 --workspaces-per-row 5 &

$key = tab
$mod = super
bind = $mod, $key, exec, hyprswitch gui --mod-key $mod --key $key --max-switch-offset 9
```

**Keyboard (reverse = grave / \` )**: Press `alt` + `$key(tab)` to open the GUI _(and switch to next window)_, hold `alt`, press `$key(tab)` repeatedly to switch to the next window, press ``$reverse(`)`` to switch backwards, release alt to switch.

```ini
exec-once = hyprswitch init --show-title &
$key = tab
$mod = alt
$reverse = grave

bind = $mod, $key, exec, hyprswitch gui --mod-key $mod --key $key --close mod-key-release --reverse-key=key=$reverse && hyprswitch dispatch
bind = $mod, $reverse, exec, hyprswitch gui --mod-key $mod --key $key --close mod-key-release --reverse-key=key=$reverse && hyprswitch dispatch -r

# use the following, if switching to the next window with the opening keypress is unwanted
#bind = alt, $key, exec, hyprswitch gui --mod-key alt_l --key $key --close mod-key-release --reverse-key=key=$reverse
#bind = $mod, $reverse, exec, hyprswitch gui --mod-key $mod --key $key --close mod-key-release --reverse-key=key=$reverse
```

**Keyboard recent (reverse = grave / \` )**: Press `alt` + `$key(tab)` to open the GUI _(and switch to previously used window)_, hold `alt`, press `$key(tab)` repeatedly to switch to the less and less previously used window, press ``$reverse(`)`` to switch to more recent used windows, release alt to switch.

```ini
exec-once = hyprswitch init --show-title &
$key = tab
$mod = alt
$reverse = grave

bind = $mod, $key, exec, hyprswitch gui --mod-key $mod --key $key --close mod-key-release --reverse-key=key=$reverse --sort-recent && hyprswitch dispatch
bind = $mod $reverse, $key, exec, hyprswitch gui --mod-key $mod --key $key --close mod-key-release --reverse-key=key=$reverse --sort-recent && hyprswitch dispatch -r

# use the following, if switching to the next window with the opening keypress is unwanted
#bind = $mod, $key, exec, hyprswitch gui --mod-key $mod --key $key --close mod-key-release --reverse-key=key=$reverse
#bind = alt $reverse, $key, exec, hyprswitch gui --mod-key $mod --key $key --close mod-key-release --reverse-key=key=$reverse
```

</details>


### Daemon (systemd managed)

hyprswitch supports being managed with systemd. You can use the provided service file [hyprswitch.service](../tree/main/assets/hyprswitch.service) for this. Just put it into `/usr/lib/systemd/user/hyprswitch.service`.
Afterwards, you can enable and start the service with: `systemctl --user enable --now hyprswitch`.

You can manage the startup arguments of hyprswitch using `/etc/default/hyprswitch` or `~/.config/hyprswitch/args.env`. (The second file takes precedent if it exists.)

Look at the [default arguments file](../tree/main/assets/hyprswitch-args) or below for examples.

<details>
<summary>example config file</summary>

```sh
HYPRSWITCH_OPTIONS="-v"
HYPRSWITCH_ARGS="--show-title --size-factor 5.5 --workspaces-per-row 4"
```

</details>

`HYPRSWITCH_OPTIONS` takes options that come before the `init` subcommand.  
`HYPRSWITCH_ARGS` takes options that come after the `init` subcommand.  
The launched command looks like this: `hyprswitch $HYPRSWITCH_OPTIONS init $HYPRSWITCH_ARGS`




## CSS
### Example custom CSS for a 4K screen

```css
/* light blue borders for active, more transparent bg and more border-radius */
:root {
    --border-color-active: rgba(17, 170, 217, 0.9);
    --bg-color: rgba(20, 20, 20, 0.8);
    --border-radius: 15px;
}

/* more margin around image for 4K screen */
.client-image {
    margin: 15px;
}

/* increased index for 4K screen */
.index {
    margin: 10px;
    font-size: 25px;
}

/* increased font size for 4K screen */
.workspace {
    font-size: 35px;
}

/* increased font size for 4K screen */
.client {
    font-size: 25px;
}
```


-----------------------------------------------------------------------


## My personal config
See [egnrse/configs](https://github.com/egnrse/configs) for the up to date version.
<details open>
<summary>Example Picture</summary>

![personal config](https://github.com/egnrse/hyprswitch/blob/main/imgs/example_personal.png)
</details>
<details>
<summary>style.css</summary>

```css
/* style.css for hyprswitch by egnrse
 * (https://github.com/egnrse/configs)
 * see also 'https://github.com/H3rmt/hyprswitch/wiki/CSS'
 */

@import "theme.css";

/* css variables */
:root {
	--border-radius: 15px;
	--border-size: 2px;
	--border-size-active: 2px;
}


* {
	font-family: "DejaVuSansM Nerd Font";
	/*transition: all 0.35s cubic-bezier(.55,0.0,.28,1.0);*/
	transition-duration: 0.3s;
	transition-property: color, width, height;
    color: @MainText;
}

/* popup per monitor (small border on the very outside) */
.monitor {
    background: @BgDark;
	border: var(--border-size) solid @BorderDark;
}
.monitor_active {
}

/* within each monitor, all open workspaces (includes WS-Number and Clients) */
.workspace {
	font-size: 25px;
	background-color: @AccentTransparent;
}
.workspace:hover {
	opacity: 1;
	background-color: @FocusFg;
}
.workspace_active {
    border: var(--border-size-active) solid @Alert;
    /*background: @MainText;*/
	background-color: @Accent;
}
.workspace_active label {
    color: @FocusFg;
}
.workspace_active:hover label {
    color: @MainText;
}
.workspace_special {
    border: var(--border-size) solid @green;
}

/* running GUI programs grouped by workspace (includes title and icon) */
.client {
	font-size: 15px;
    background: @TextDark;
	border: 1px solid @TextDark;
	margin: 1px;
}
.client label {
	margin-top: 3px;
}
.client:hover {
	font-weight: bold;
	background-color: @Accent;
}
.client:hover label {
    color: @FocusFg;
	transition-property: none;
}
.client_active {
    border: var(--border-size-active) solid @Alert;
	background-color: @TextDark;
}
.client-image {
    background: @Background;
}

/* disabled currently, a number uniqe to eather clients or workspaces */
.index {
    background: @FocusBg;
    color: @FocusFg;
	border: var(--border-size) solid @TextDark;
}
```
</details>

<details>
<summary>theme.css</summary>

```css
/* Custom Theme by egnrse
 * (https://github.com/egnrse/configs)
 * should be in sync with `egnrseTheme.sh`
 * currently only supports colors
 *
 * COLORSCHEME:
 *  #0A060E
 *  #180E1E
 *  #350F3F
 *  #1C6579
 *  #35C1E7
 *  #FCD4F6
 *
 * AlertColors:
 *  #C1334A
 *  #280C1B
 *
 * bg - background
 * fg - foreground
 * br - border
*/

/* Main Colors */

@define-color Background	rgba(17,17,27,0.733);	/* #180E1EBB */
@define-color MainText		#FCD4F6;
@define-color BgDark		rgba(10,6,14,0.733);	/* #0A060EBB */
@define-color TextDark		#1C6579;

@define-color Accent		#350F3F;

@define-color MainTextTransparent	rgba(252,212,246 ,0.733);	/* #FCD4F6 */
@define-color BackgroundSolid		#180E1E;
@define-color AccentTransparent		rgba(53,15,63,0.733);	/* #350F3F */

@define-color FocusFg		#35C1E7;
@define-color FocusBg		@MainText;
@define-color Focus2Fg		@FocusFg;
@define-color Focus2Bg		@Accent;

@define-color FocusBgTransparent	@MainTextTransparent;


@define-color Border		@FocusFg;
@define-color BorderDark	@Focus2Bg;
@define-color Alert			#C1334A;
@define-color AlertDark		#280C1B;


/* State Colors */

@define-color green			  #77DD77;
@define-color yellow		  #EEEE77;
@define-color blue			  #AA87FF;


@define-color charging        @green;
@define-color full            @MainText;
@define-color good            @MainText;
@define-color warning         @MainText;
@define-color critical        @Alert;




/* old things */
@define-color active-bg       rgba(147,152,178,0.9);
@define-color active-fg       #11111b;

@define-color hover-bg        rgba(69,71,90,0.7);
@define-color hover-fg        #cdd6f4;

/* Module Colors */

@define-color module-fg       #f5e0dc;
@define-color workspaces      #181825;

@define-color cpuinfo         #181825;
@define-color memory          #1e1e2e;
@define-color cpu             #313244;
@define-color distro-fg       #000000;
@define-color distro-bg       #9399b2;
@define-color time            #313244;
@define-color date            #1e1e2e;
@define-color tray            #181825;

@define-color pulseaudio      #181825;
@define-color backlight       #1e1e2e;
@define-color battery         #313244;
@define-color power           #9399b2;
```
</details>

I use it with the options:
```lua
-- hyprland/vars.lua  
local vars = {}
vars.mainMod = "SUPER"
vars.logPath = os.getenv("HOME") .. "/.config" -- path for log files

vars.windowSwitchInit = "hyprswitch init --show-title --size-factor 6 --workspaces-per-row 3 --custom-css " .. os.getenv("HOME") .. "/.config/hyprswitch/style.css >> " .. vars.logPath .. "/hyprswitch/hyprswitch.log 2>&1"
vars.windowSwitchRun = "hyprswitch gui --mod-key " .. vars.mainMod .. " --key TAB --max-switch-offset 0 --include-special-workspaces --switch-type workspace"
return vars
```
```lua
-- hyprland.lua
local vars = require("hyprland.vars")
local mainMod = vars.mainMod
hl.bind(mainMod .. " + Tab", hl.dsp.exec_cmd(vars.windowSwitchRun))

hl.on("hyprland.start", function ()
	hl.exec_cmd(vars.windowSwitchInit)
end)
```