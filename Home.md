# JePiAlert - Welcome

Jenkins Raspberry PI Alert/Status Visualizer

Simple Java Application that retrieves status from Jenkins/Hudson Jobs and turns on GPIO Pins on Raspberry PI to visualize Jobs (Test-) status.

## Preparation

Check for working JDK Environment on your Raspberry PI: https://github.com/sd-f/raspberry-demo-blinking

## Build

run: `mvn clean install`

## Starting and Monitoring

run: `sudo java -jar jepialert-1.0-SNAPSHOT-full.jar > jepialert.log`

* PIN0 (low) --> Errors in any Test-Jobs
* PIN1 (low) --> One of the Test-Jobs is currently building (running)

Your can either "tail -f jepialert.log" or use a RESTful interface with an app-server like tomee, see https://github.com/sd-f/jepialert-logviewer

## Configuration

Jenkins host, user, password and jobs can be configured in conf/jepialert.properties (put conf folder in same directory as your jar file)

Structure

* `/jepialert-XXX.jar`
* `/conf`
* `/conf/jepialert.properties`

## Usage/Ideas

I put my PI into a Toaster and connected the GPIO Pins to a 2 channel Relais for enabling electric sockets for any kind of visualization.

see images [here](https://github.com/sd-f/jepialert/wiki/Images)