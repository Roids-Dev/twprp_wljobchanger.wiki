# Templates
- `main_cl.lua` job command template
```lua
-------------------------------------------------
-- JOB NAME --
RegisterCommand('EXAMPLE', function()
    local job1 = EXAMPLE
    local job2 = 'EXAMPLE'
    TriggerServerEvent('wlcheck', job1, job2)
end)
-- /JOB NAME --
-------------------------------------------------
```

- `config.lua` Job table template
```lua
----- JOB NAME -----
jobname =
{
	"steam:id64hex",--"example 1"
	"steam:id64hex",--"example 2"	
}
-----/JOB NAME -----
```