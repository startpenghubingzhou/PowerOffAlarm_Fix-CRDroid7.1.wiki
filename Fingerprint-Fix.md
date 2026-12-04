With `PowerOffAlarm_Fix-CRDroid7.1` work, the power-off alarm clock will work. However, I found that the fingerprint will not work with some self-compiled kernel since the canceled auto-start service of the fingerprint HAL. (e.g. BakaSU kernel) 
In the latest release(1.3), I fixed this issue by delaying the start time of the the fingerprint HAL. The default delay time is 60s, which will fix the issue but is too long. If you need to change the delay time, you can follow with this guide:

1.Create a new file named `power_off_alarm_fix_data` in `/data/local/tmp`

2.Add it with:
```
delay=40
log=0
```

`delay` is the time you need to delay. I recommand that setting it with more than 30s.

Set `log=1` will write the log to `/data/local/tmp` so that you can find out the issue why this fix not work.

Good luck! 