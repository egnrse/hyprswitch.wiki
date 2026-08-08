Welcome to the hyprswitch wiki!

For some usage information and more parameters see below. You might also want to look at the [Theming](https://github.com/egnrse/hyprswitch/wiki/01-%E2%80%90-Theming) and [Examples](https://github.com/egnrse/hyprswitch/wiki/02-%E2%80%90-Examples) pages.

## Usage
> [!NOTE]
> This is for version 5.0.0+ (with the Lua API).

To use the GUI, you need to start the daemon first with eg. `hyprswitch init`. It is recommended to start the daemon through hyprland using [autostart](https://wiki.hypr.land/Configuring/Basics/Autostart/), by putting the following into your [hyprland config](https://wiki.hypr.land/Configuring/).  
```lua
hl.on("hyprland.start", function ()
	hl.exec_cmd("hyprswitch init --show-title")
end)
```  


Subsequent calls to hyprswitch (with the  `gui`/`dispatch`/`close` subcommands) will send the command to the daemon which will execute the command and update the GUI.


## Parameters

**For a full updated list use the `--help` argument (eg. `hyprswitch gui --help`).**

- `--help`/`-h` shows help (also works with subcommands)
- `--dry-run`/`-d` print the command that would be executed instead of executing it (daemon/simple doesn't switch, client doesn't send command to daemon)
- `-v` increase the verbosity level (`-v`: debug, `-vv`: trace) (use the [RUST_LOG](https://docs.rs/tracing-subscriber/latest/tracing_subscriber/filter/struct.EnvFilter.html) env-var for more control)
- `--quiet`/`-q` turn off all output (except when using `--dry-run`)

### Subcommand: `init`
- `init` initialize and start the daemon
    - `--custom-css <PATH>` specify a path to custom CSS file
    - `--show-title` [default=true] show the window title instead of its class in overview (fallback to class if title is empty)
    - `--workspaces-per-row` [default=5] limit amount of workspaces in one row (overflows to next row)
    - `--size-factor` [default=6] the size factor (float) for the GUI (original_size / 30 \* size_factor)


### Subcommand: `gui`
- `gui` opens the GUI
    - `--mod-key <MODIFIER>` [required] the modifier key used to open the GUI  
	Options: super/super_l/super_r, alt/alt_l/alt_r, ctrl/ctrl_l/ctrl_r  
	(You might want to use a variable, see [Examples](#examples))
    - `--key <KEY>` [required] the key to used to open the GUI (eg. tab)  
	(You might want to use a variable, see [Examples](#examples))
    - `--reverse-key <KEYTYPE>=<KEY>` [default=`mod=shift`] the key used for reverse switching  
	Format: `reverse-key=mod=<MODIFIER>` or `reverse-key=key=<KEY>`  
	(eg. `--reverse-key=mod=shift`, `--reverse-key=key=grave`)
    - `--close <TYPE>` how to close hyprswitch  (`Return` or clicking a window always closes, `ESC` always kills)  
	Options:
        - `default` [default] close when pressing the `mod key` + `key` again (eg. `SUPER + TAB`) or an index key (eg. 1, 2, 3)
        - `mod-key-release` close when releasing the `mod key` (eg. `SUPER`)
    - `--max-switch-offset <MAX_SWITCH_OFFSET>` [default=6] the maximum offset you can switch to, with number keys (0 disables number keys switching and hides indexes in the GUI)
    - `--hide-active-window-border` hide the active window border in the GUI (also hides the border for the selected workspace and monitor)
    - `--monitors` show the GUI only on this monitor [default: display on all monitors]  
	Get the available values by executing: `hyprctl monitors -j | jq '.[].name'`  
	Examples: `--monitors=HDMI-0,DP-1` / `--monitors=eDP-1`  
	(You might want to use this together `-show-workspaces-on-all-monitors` as using arrow keys to select windows on different monitors will still be possible. Or use `--filter-current-monitor` to only show windows of the current monitor.)
    - `--show-workspaces-on-all-monitors` show all workspaces on all monitors [default: only show workspaces on the corresponding monitor]
	- gui also supports the options from `simple` (except `--offset` and `--reverse`)

### Subcommand: `simple`
- `simple` switch without using the GUI / Daemon (switches directly)
    - `--reverse`/`-r` reverse the order of windows / switch backwards
    - `--offset`/`-o <OFFSET>` switch to a specific window offset (default 1)
    - `--include-special-workspaces` include special workspaces (eg. scratchpad)
    - `--filter-same-class`/`-s` only switch between windows that have the same class/type as the currently focused
      window
    - `--filter-current-workspace`/`-w` only switch between windows that are on the same workspace as the currently
      focused window
    - `--filter-current-monitor`/`-m` only switch between windows that are on the same monitor as the currently focused
      window
    - `--sort-recent` sort windows by most recently focused (only works with `--switch-type client`)
    - `--switch-type` switches to next/previous workspace/client/monitor
        - `client` [default] switch to next/previous client
        - `workspace` switch to next/previous workspace
        - `monitor` switch to next/previous monitor
