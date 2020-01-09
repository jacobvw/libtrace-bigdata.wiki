(WORK IN PROGRESS)

In this tutorial we will walk through the process of creating a plugin to count the number packets observed every X seconds. Results will be generated and tallies will be clear after each time interval.

### Step 1
We first need to checkout the latest version of the source code and build it, This will confirm the development environment has all the require dependencies to correctly create the plugin. Follow instructions under "building from source" available [here](https://github.com/jacobvw/libtrace-bigdata/wiki/Installation)

### Step 2
Now that our development environment is setup its time to create the plugin source and header files. The naming convention used for these are as follows:  

module_MODULENAME.cc (source file)   
module_MODULENAME.h (header file)  

Now go ahead and create the source and header files within the lib directory for this tutorial they will be named:   

module_observed_packets.cc   
module_observed_packets.h

### Step 3





 