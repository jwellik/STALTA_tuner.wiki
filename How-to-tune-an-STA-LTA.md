More info coming. In the meantime, check out this document from a former engineer at Kinemetrics:

https://gfzpublic.gfz-potsdam.de/rest/items/item_4097_3/component/file_4098/content

Please note that this document is mainly aimed at tectonic earthquake detection. Here are some salient points that are generally applicable or aimed at volcano seismology.

*STA:*
* STA should be _longer_ than a few periods of the expected seismic signal (i.e., if your peak of your signal lasts about 0.5 seconds, you want STA to be at least 1.0-1.5 seconds)
* STA should be _shorter_ than the shortest events you want to detect

* _Shorter durations for STA will make your algorithm more sensitive to smaller events, but it will also make it more sensitive to noise spikes. Longer durations for STA will make your algorithm less sensitive to both._

*LTA:*
