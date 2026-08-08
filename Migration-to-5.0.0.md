Hyprland has switched from hyprlang to lua, this also changes the API hyprswitch uses.

> [!WARNING]
> If you are still using a `hyprland.conf` DO NOT switch to the versions >5.0.0, it will not work for you.  
> For the old version see git branch: [old-preLuaAPI](../tree/old-preLuaAPI)

Previously:
```ini
exec-once = hyprswitch init &

$key = tab
bind = super, $key, exec, hyprswitch gui --mod-key super --key $key
```

Now:
```lua
-- Initialize the hyprswitch daemon on startup
-- (https://wiki.hypr.land/Configuring/Basics/Autostart/)
hl.on("hyprland.start", function ()
	hl.exec_cmd("hyprswitch init --show-title")
end)

-- Bind SUPER + TAB to open the hyprswitch GUI
-- (https://wiki.hypr.land/Configuring/Basics/Binds/)
hl.bind("SUPER + TAB", hl.dsp.exec_cmd("hyprswitch gui --mod-key SUPER --key TAB"))
```
## 1. Update your Hyprland config to Lua
Generally:
- change `exec-once [...]` to `hl.dispatch(hl.dsp.exec_cmd([...]))`
- put autostart jobs into: `hl.on("hyprland.start", function () [...]`
- add key bindings with: `hl.bind({key}, {dispatcher})`

## 2. change modifiers to SCREAMING_SNAKE_CASE
In hyprswitch commands modifiers now use SCREAMING_SNAKE_CASE (which is the same as Hyprland).

eg. `super_l` -> `SUPER_L`
