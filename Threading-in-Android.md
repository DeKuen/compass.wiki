Right now everything is still running on the main thread.

These are my notes on the possibilities to offload work to background threads.

# Services
Tried having a service to listen to the sensor events, seemed overkill just for this purpose

# HandlerThread and Handler
Possibly the right solution.

## Update UI or send to other threads with

... (list options) Looper, Handler
* view.post(Runnable runnable)
* handler.handleMessage(Message message) : S

## Links
* https://www.androiddesignpatterns.com/2013/01/inner-class-handler-memory-leak.html

# ViewModel and LiveData
Also seems legit to use, might be slightly overkill but handy to get used to for further development.

## Links
* https://developer.android.com/topic/libraries/architecture/viewmodel
* https://developer.android.com/topic/libraries/architecture/livedata
* https://developer.android.com/topic/architecture/ui-layer/stateholders




