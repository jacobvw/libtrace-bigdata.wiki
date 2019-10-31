Plugins are designed to register callback functions to the events relevant to its operation.   
Refer to [events](https://github.com/jacobvw/libtrace-bigdata/wiki/Events) for available events to input/output plugins.

## Writing Input Plugins

Input plugins are used to implement the packet analysis and measurement logic into the system.

An example input plugin template is available [here](https://github.com/jacobvw/libtrace-bigdata/blob/master/examples/input_pluggin.cc). Alternatively refer to the currently available input plugins. 

## Writing Output Plugins
Ouput plugins are used to export the results generated from input plugins into third-party application in order to perform analytics and/or visualizations with.

An example output plugin template is available [here](https://github.com/jacobvw/libtrace-bigdata/blob/master/examples/output_plugin.cc). Alternatively refer to the currently available output plugins. 

## Running Your Plugin
Once your plugin is ready to be compiled you can include your plugin with libtrace-bigdata by performing the following:

1. Move the plugin file(s) into the lib directory
2. Include the plugin header file inside lib/bigdata.h
3. Call the plugin initialization function in the init_modules() function found inside lib/bigdata.cc
4. Add the plugin source files to bigdata_SOURCES inside lib/Makefile.am
5. Add the plugins YAML configuration to the main configuration file
6. Recompile the application with:
```
    ./configure
    make
    make install
```
7. Test the plugin and create a pull request to include in the main application