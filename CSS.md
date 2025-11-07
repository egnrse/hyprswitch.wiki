A placeholder page with my personal config.

<details open>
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


/* did not test those yet */
.launcher {
    background: pink;
}
.launcher-entry {
    background: greenyellow;
}
.launcher-list {
    background: blue;
}
.launcher-item {
    background: red;
}
.launcher-item-selected {
    background-color: aqua;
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
```ini
# GUI window switcher
exec-once = hyprswitch init --show-title --size-factor 6 --workspaces-per-row 3 --custom-css
$windowSwitchRun = hyprswitch gui --mod-key $mainMod --key $key --max-switch-offset 0 --include-special-workspaces --switch-type workspace

$mainMod = super
$key = tab
bind = $mainMod, $key, exec, $windowSwitchRun
```