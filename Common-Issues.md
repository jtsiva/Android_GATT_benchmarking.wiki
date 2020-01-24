If scanning or advertising in inexplicably not working there are a few causes:
- location is turned off -- because BLE requires location permission (coarse or fine) you need to have location turned on
- you didn't ask for the proper permissions -- bluetooth, bluetooth admin, and location (coarse or fine)
- you didn't set a scan filter
- the adapter is in a messed up state and you need to turn on airplane mode for a few moments to allow things to reset (you can also reset the adapter programatically)