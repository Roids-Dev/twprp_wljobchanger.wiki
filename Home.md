# Templates
- `main_cl.lua` job command template
```lua
-------------------------------------------------
-- JOB NAME --
RegisterCommand('job_command', function()
    local job1 = job_name
    local job2 = 'job_name'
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
	"steam:id64hex",--"Username"
	"steam:id64hex",--"Username"	
}
-----/JOB NAME -----
```