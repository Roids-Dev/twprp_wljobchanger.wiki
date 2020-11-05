# Templates
- `main_cl.lua` job command template
```lua
-------------------------------------------------
-- JOB NAME --
-------------------------------------------------
RegisterCommand('job_command', function()
    local job1 = job_name
    local job2 = 'job_name'
    TriggerServerEvent('wlcheck', job1, job2)
end)
-------------------------------------------------
-- /JOB NAME --
-------------------------------------------------
```
Here's an example
```lua
-------------------------------------------------
-- BANKER --
-------------------------------------------------
RegisterCommand('banker', function()
    local job1 = police
    local job2 = 'police'
	TriggerServerEvent('wlcheck', job1, job2)
end)
-------------------------------------------------
-- /BANKER --
-------------------------------------------------
```

- `config.lua` Job table template
```lua
----- JOB NAME -----
jobname =
{
	"steam:id64hex",--"Username"
	"steam:id64hex",--"Username"	
}
-----/JOB NAME -----
```