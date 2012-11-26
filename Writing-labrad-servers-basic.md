### Optional Methods

#### initServer

#### stopServer

The stopServer method is meant for cleanup actions that have to be called when the server is required to stop. This method is executed, for example, when the nodeserver #needlink is stops running the server, or whenever the server exits with an error such as the identification error. #needlink.

Note that stopServer may return a deferred, which means that one can ``yield`` inside the method. with additional ``@inlineCallbacks`` decorator. #needlink

#### initContext


