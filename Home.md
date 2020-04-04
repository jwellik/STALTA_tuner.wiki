STA/LTA settings can have a major affect on your ability to automatically detect events on your network. This program allows you to interactively adjust different STA/LTA parameters to improve your network processing. There are no right answers for tuning your STA/LTA algorithm. Keep adjusting until you find something that represents your data well.

Options that you can adjust interactively are:
* STA/LTA algorithm ([ObsPy — Full list of options](https://docs.obspy.org/tutorial/code_snippets/trigger_tutorial.html#available-methods))
* STA and LTA window length
* trigger on/off thresholds

If you use multiple stations, you can also use the configuration file to set the number of stations that must exceed the threshold to produce a trigger.

Data can be loaded from IRIS or a Waveserver. Future capability to load SAC and SEED files is coming.

Here is an example of what the STA/LTA_tuner will look like in your browser. Choose the start time of your 30' data chunk, the algorithm, the STA and LTA windows, and trigger on/off thresholds. These data are from Mount St. Helens. These stations have good signal to noise ratio, so the default values work well. Continue reading for examples of stations with more noise.

![](https://github.com/jwellik/STALTA_tuner/blob/master/lib/MSH_classic.png)

Here is an example from a very noisy analog station at Agung. The default values produce a lot of false triggers. Way too many!

![](https://github.com/jwellik/STALTA_tuner/blob/master/lib/Agung_classic.png)

We can greatly reduce the false triggers simply by switching to a Recursive STA/LTA.

![](https://github.com/jwellik/STALTA_tuner/blob/master/lib/Agung_recursive.png)

Much better.