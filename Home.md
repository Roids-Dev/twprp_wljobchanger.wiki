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
    local job1 = banker
    local job2 = 'banker'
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
Here's an example
```lua
----- BANKER -----
jobname =
{
	"steam:110000105ff47bc",--"Roids#9759"
	"steam:id64hex",--"Username"	
}
-----/BANKER -----
```
I don't actually know whos steam id that is btw. just a random example.