If set, the scheduler will create a plan for charging at the very lowest hours available til the set departure-time.

Schedule is created through service-call:

```yaml
action: peaqev.scheduler_set
data:
  charge_amount: 7.2
  departure_time: 2022-06-02 07:00
  schedule_starttime: 2022-06-01 18:00 #OPTIONAL
```
_the datetime inputs must be the format provided here. IE yy-mm-dd hh:mm_
You may add a parameter for `schedule_starttime` should you wish to pre-set a future schedule. If you do not provide this parameter, the starttime is at the time of the service-call. Your departure-time must of course be _after_ the start-time.

`charge_amount` is in kWh
`override_settings` is a dormant setting which currently is always false. In future releases this bool-setting will allow you to override the min/max prices and also possibly the set peak.

To cancel a schedule before it is ended (it will auto-cancel on completion) you may call `peaqev.scheduler_cancel`. No parameters needed there.


This feature can be used to help Peaqev get you the very cheapest charging-hours. It is currently the cheapest way of charging we can offer, but is still of course combined with the peak-avoidance algorithm.
The scheduler will also constantly re-evaluate itself, for instance if you override the hours meanwhile, or the projected charge is greater or smaller than the scheduler initally thought (it will calculate based on your peak and a new running 24h-average consumption). Therefore you may see that the non-hours shift during a schedule.


