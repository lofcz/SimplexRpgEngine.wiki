<p align="center">
  <img src="http://stagl.cz/imageHosting/simplex/alarms.png"/>
</p>

Alarms are a simple way to execute some code after a known number of steps. Since FPS may vary either due to a slow system executing your game or a different screen refresh rate (most systems targets 60 fps, yet 144 fps is becoming common). Therefore specifying a number of steps is more secure than specifying delta time. Once alarm is set, it decreases the time of steps given by _1_ each step. Once _0_ is reached, the event `EvtAlarmN` is triggered and alarm is set to _-1_. Simplex comes with 16 alarms predefined. Alarms are initialized on the first use (on a first `alarm_` call in the instance). Therefore if you need a single alarm only, it is to consider whether alarms are needed, since you will get all of them loaded into the memory. 

# Alarm Functions
- [alarm_set](https://github.com/lofcz/SimplexRpgEngine/wiki/alarm_set)
- [alarm_get](https://github.com/lofcz/SimplexRpgEngine/wiki/alarm_get)
- [alarm_get_running](https://github.com/lofcz/SimplexRpgEngine/wiki/alarm_get_running)
- [alarm_set_running](https://github.com/lofcz/SimplexRpgEngine/wiki/alarm_set_running)