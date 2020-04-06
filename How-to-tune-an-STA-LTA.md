More info coming. In the meantime, check out this document from a former engineer at Kinemetrics:

https://gfzpublic.gfz-potsdam.de/rest/items/item_4097_3/component/file_4098/content

Please note that this document is mainly aimed at tectonic earthquake detection. Here are some salient points that are generally applicable or aimed at volcano seismology.

**STA:**
* STA should be _longer_ than a few periods of the expected seismic signal (i.e., if your peak of your signal lasts about 0.5 seconds, you want STA to be at least 1.0-1.5 seconds)
* STA should be _shorter_ than the shortest events you want to detect
* _Shorter durations for STA will make your algorithm more sensitive to smaller events, but it will also make it more sensitive to noise spikes. Longer durations for STA will make your algorithm less sensitive to both._

**LTA:**

This is basically an attempt to measure the average amplitude of noise before a signal.
* LTA should be longer than a few periods of normal fluctuations in background noise.
* _Short_ LTA windows allow the LTA value to adjust, which can keep the STA/LTA ratio low even if seismic amplitude in the STA is growing. This diminishes trigger sensitivity.
* _Longer_ LTA windows are generally more sensitive.
* _Too long_ of LTA windows on stations with high seismic rates might include too many previous events, thus making the algorithm less sensitive.

See the above document for more discussion and examples.