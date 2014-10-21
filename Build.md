This page describes the build process of IsoApplet.

## Requirements
Following requirements must be fulfilled in order to be able to compile and build the binary.

### Java Card SDK 
You have to use version 2.2.2 which can be found at oracle.com. Follow the installation instructions carefully. Most importantly, the environment variable JC_HOME must be properly set. Building with newer versions is untested.

### Apache ant
Ant is used as the build tool for this project. Additionally, the Java Card ant-tasks must be installed for ant (the "jctasks.jar" file, i.e. copy $JC_HOME/ant-tasks/lib/jctasks.jar to $ANT_HOME/lib).

## Build process
Note that following instructions are based on Linux operating systems. It _should_, however, work on Windows as well.

There is a simple ant build script that can be used without any IDE. Just invoke
```
$ ant
```
int the IsoApplet directory. The pki.cap-file to install on the smartcard will be located at 
```
IsoApplet/dist/net/pwendland/javacard/pki/javacard/pki.cap
```
Ant will automatically copy the Java Card API export files from $JC_HOME/api_export_files to a new classes-directory in the working directory.


To clean the working directory, invoke `$ ant clean`.

***
Finally, you can proceed with the [installation of the applet](https://github.com/philipWendland/IsoApplet/wiki/Installation).