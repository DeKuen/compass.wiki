Right now everything is still running on the main thread.

These are my notes on the possibilities to offload work to background threads.

# Services
Tried having a service to listen to the sensor events, seemed overkill just for this purpose

# HandlerThread and Handler
Possibly the right solution.

## Update UI with:

... (list options)

