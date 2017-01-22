# Calling the library
As with any library that has a pure C interface, two methos exist
- Link against libESRI, static or dynamic when building the host app
- Load the dynamic library during runtime, find the functions and call them

# libESRI
## Concepts
### Instances  
An instance represents libESRI and there can be multiple instances per application.  
- Create an instance with `EsriCreateInstance()` - it returns a `void*`
- Set the callbacks, see Callbacks
- Run an Instance with `EsriStartInstance(pointerToInstance, port, maxConnections)`
- When finished, release the instance with `EsriDeleteInstance(pointerToInstance)`

## Callbacks
Callbacks are used to communicate with the application.  
All callbacks are optional, meaning that a nullptr can be passed instead of a function.


Currently 6 callbacks are used
- `OnProvideWelcomeMessage` when a new client connects  
   Always the first callback to be called.  Called only once.  
   Return a pointer to a string that will be displayed to the client.
- `OnGetCurrentDirectory` when a client connects, after the welcome message was sent
   My be called multiple times.  
   Is actually the prompt text and has little todo with directories
- `OnProvideCommands` for autocompleting
   Return a pointer to `;`-seperated list of commands.  May be called multiple times.  
   Will be used in autocompletition of the tellnet
- `OnCommitCommand` when the client pressed enter
   The heart of libESRI.  Provides a string of the text that was entered.  
   Provides the `void* terminal` to communicate with the client
- `OnExit` - when a client disconnects  
   Called only once.
   No more callbacks will be called for this client afterwards.
- `fnHandlerOnAbortCommand` when CTRL-C is pressed  
   Cancel your async work an call `EsriPromptTerminal()` to re-enable the terminal

All callbacks provide at least two parameter
- `void* handler` to identify which client is meant
- `void* userData` specified by the application

Callbacks are set with `EsriSetHandlersForInstance()` **BEFORE** `EsriStartInstance()`  
This method takes a lot of parameter, in order
- `void* instance` instance to configure
- `void* userData` pointer provided by the application
- `fnHandlerOnProvideWelcomeMessage` self-explaining
- `fnHandlerOnGetCurrentDirectory` self-explaining
- `fnHandlerOnProvideCommands` self-explaining
- `fnHandlerOnCommitCommand` self-explaining
- `fnHandlerOnExit` self-explaining

## Sync Commands
When `fnHandlerOnProvideCommands` is called, call `EsriPromptTerminal()` when processing has finished.  
This will most likely before the `return` of the callback.

## Async command
When `fnHandlerOnProvideCommands` is called, do not call `EsriPromptTerminal()`  
This enters command mode of the terminal, where all input is ignored.  
When the async task is finished, call `EsriPromptTerminal()` to re-enable the terminal


When CTRL-C is pressed, the application recevies `fnHandlerOnAbortCommand()`  
Cancel the async work and call `EsriPromptTerminal()` once it has been fully canceled.

## Multiple async commands
Is a logical combination: start an async worker but call `EsriPromptTerminal()` anyway.  
With the terminal re-enabled, the user can start more async commands.  
Make sure that the calls to `EsriSendToTerminal()` and are synchronized on the application side since they are not in libESRI.

## Communicating with the client
Sending data to the client is only possible inside the `fnHandlerOnCommitCommand` callback.  
This is because it's the only callback which provides the `void* terminal` pointer.  
Call `EsriSendToTerminal(void* terminal, const char* messageLength, int messageSize)` to send text to the client

To re-enable the terminal after a command has been received, use `EsriPromptTerminal()`

## Linebreaks in strings
libESRI inserts linebreak in the welcome message and after every commit command.  
This is so that an application using it does not have to add "\r\n" into it's strings.  
But for multiple output lines created by complex commands, "\r\n" can of course still be used.  
Beware that it's still telnet and that \n won't reset to the beginning of the line and that \r\n is needed

## Multithreading
Upon calling `EsriStartInstance()` a new thread is created to listen to the given tcp port.  
For every client that connects, a new port is opened.  
This means that callbacks can be called concurrently from different clients.  
Locking may be needed when the application does not support that.

## Thread safety
The application must fullfill the following promises
- the same instance must not be modified by multiple threads in parallel
- `EsriSendToTerminal` on the same handler must not be called by different threads in parallel
- `EsriPromptTerminal` on the same handler must not be called by different threads in parallel
- On the same handler, `EsriSendToTerminal` an `EsriPromptTerminal`must not be called by different threads in parallel

## Exiting gracefully
Calling `EsriDeleteInstance()` will shutdown all clients gracefully.  
It will also join all client threads.

## Winsock
`EsriCreateInstance()` will call `WSAStartup()`    
`EsriDeleteInstance()` will call `WSACleanup()`  
This should work since these calls are reference counted.  
Meaning: Deleting an instance of ESRI *should not* unload Winsock from the host application when it's loaded somewhere else.
