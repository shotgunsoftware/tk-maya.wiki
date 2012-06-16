
The Maya engine contains a standard platform for integrating Tank Apps into Maya.
It is light weight and straight forward and adds a Tank menu to the maya menu.

<center>
![Maya Menu](images/maya_menu.png) 
</center>
    
    
    
# Information for App Developers
    
## Context tracking   

The Maya Engine will switch context automatically when files are loaded. Whenever a file is loaded,
the engine will look at the file, try and resolve a context from it. Since the Maya engine also 
actively sets the currently shotgun project, this may change when a file is opened.

## Maya Project Management

Whenever the Maya engine starts, it will set the Maya Project to point at a location defined
in the settings for this engine. This means that the Project may also change when a new file
is opened. The details relating to how the maya project is set based on a file can be 
configured in the configuration file, using the template system.

## Queue Implementation

The Maya Engine implements the Engine Queue interface using the standard Maya progress report
toolbar. If you have code that is processing slowly, it probably make sense to wrap it via the
queue in order to enhance the user experience.

The following code illustrates how the queue can be used:

    :::python
    def progress_test(sleep_time, progress_callback):
        # dummy process that sleeps and then reports progress
        for x in range(100):
            time.sleep(sleep_time)
            progress_callback(x)
    
    # put some stuff on the queue
    app.engine.add_to_queue("Fast sleeper", progress_test, {"sleep_time": 0.01})
    app.engine.add_to_queue("Slow sleeper", progress_test, {"sleep_time": 0.05})
    
    # and execute the queue - this call is blocking until the queue is empty
    app.engine.execute_queue()    

This would result in the following output in Maya:

<center>
![Maya Queue](images/progress.png) 
</center>


