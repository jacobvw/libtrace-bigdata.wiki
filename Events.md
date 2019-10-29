Setup events (Input/Output Plguins):
* config event - This is triggered before the packet processing and reporting threads are created. This is used parse any module configuration from the configuration file.

Input Plugin events:
* starting event - When the packet processing thread events start, each thread will trigger this event. This is used to setup any packet processing thread storage for the module.

* packet event - This event is triggered when a packet is received. Any BPF filters applied by the module will also apply to the modules packet event.

* protocol event - Each protocol has its own event. A plugin may register for the HTTP protocol event in which would trigger the HTTP event for the plugin when a HTTP packet is received.

* stopping event - When the packet processing threads stop (only when the application stops), each packet processing thread will trigger this event. This is used to cleanup any allocated storage or flush remaining results before the application stops.

* tick event - A plugin may subscribe to the tick event supplying a regular interval in which to be notified. Each packet processing thread will trigger the tick event. This is used to export results at regular time intervals.

* flow start event - Is triggered when the first packet is seen for a new flow.

* flow end event - Is triggered when a flow has not received any packets a timeout period and the flow is assumed to have ended.

* clear event - Is used to clear any results stored within the plugin. This is triggered when the output for a periodic interval needs to be aligned to the nearest whole value

* combining event - Is triggered when a result is received and needs to be combined with other results for the same time period.

Output Plugin Events:
* starting event - When the reporting thread first starts (On application launch). Is used to allocate storage used by the reporting thread.

* result event - Is triggered when a result is received and is ready to be exported.

* stopping event - When the reporting thread stops (only when the application stops). Is used to cleanup any allocated storage within the reporting thread.