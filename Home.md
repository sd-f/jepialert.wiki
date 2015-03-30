# JePiAlert - Welcome

Jenkins Raspberry PI Alert/Status Visualizer

Simple Java Application that retrieves status from Jenkins/Hudson Jobs and turns on GPIO Pins on Raspberry PI to visualize Jobs (Test-) status.

## Preparation

Check for working JDK Environment on your Raspberry PI: https://github.com/lr86/raspberry-demo-blinking

## Build

run: `mvn clean install`

## Starting and Monitoring

run: `sudo java -jar jepialert-1.0-SNAPSHOT-full.jar > jepialert.log`

Your can either "tail -f jepialert.log" or use a RESTful interface with an app-server like tomee, see https://github.com/lr86/jepialert-logviewer