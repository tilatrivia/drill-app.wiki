# Contents
* [Contents](https://github.com/tilatrivia/drill-app/wiki/Design-Overview#contents "Jump to Contents")
* [Overview](https://github.com/tilatrivia/drill-app/wiki/Design-Overview#overview "Jump to Overview")
* [Specification](https://github.com/tilatrivia/drill-app/wiki/Design-Overview#specification "Jump to Specification")
    * [Name](https://github.com/tilatrivia/drill-app/wiki/Design-Overview#name "Jump to Name")
    * [Features](https://github.com/tilatrivia/drill-app/wiki/Design-Overview#features "Jump to Features")
* [Implementation](https://github.com/tilatrivia/drill-app/wiki/Design-Overview#implementation "Jump to Implementation")
    * [Technologies](https://github.com/tilatrivia/drill-app/wiki/Design-Overview#technologies "Jump to Technologies")
    * [Components](https://github.com/tilatrivia/drill-app/wiki/Design-Overview#components "Jump to Components")
    * [Functionality](https://github.com/tilatrivia/drill-app/wiki/Design-Overview#functionality"Jump to Functionality")
    * [Interactions](https://github.com/tilatrivia/drill-app/wiki/Design-Overview#interations "Jump to Interactions")


# Overview
Designed and built by Truman Kautzman

This application is for the designing and generation of marching drill charts for distribution to performers and instructors. It is centered on a what-you-see-is-what-you get chart editor and can render transitions between charts to aid in design. The app's workflow should allow for maximum expression by providing ample tools and customizability without cluttering the editor.


# Specification

## Name
In order to make the software feel more ubiquitous and sleek a one or maybe two word name would be best. Something that suggests the higher quality of work that can be done with the software.

Ideas:
* Full Stride
* Keyset
* Keystep

## Features
The goals of this app are to help the user, a drill designer, create the drill that they would like to, consider it's contribution to the music, assess performability, and create deliverables that effectively relay the designer's vision. Further developments could allow for collaboration on more aspects of a show.

__Create Drill__
- WYSIWYG Editor
- Variety of selection tools
- Variety of manipulation tools
- Variety of form creation tools
- Importing of tool scripts

__Consider Music__
- Animated playback
- Syncing playback to audio, MIDI, or musicXML
- Organized notes for design ideas

__Assess Performability__
- Display transition statistics
- Aggregation of information about difficulty

__Create Deliverables__
- Tools automatically generate applicable comments
- Exporting of charts and performer sheets



# Implementation

## Technologies
* Node - packages
* SVG.js - easier interface between SVGs and javascript for creating the WYSIWYG editor.

## Components

### GUI
Interfaces between HTML and the javascript. No other component should have to deal with the DOM with the exception of the SVG handling done by the editor.

### Performers
Maintains all details about the performers in memory. Maintains an object with all information and functions for manipulating and accessing performer information.

### Editor
Renders the drill chart. Displays visual aids for tools. Shows the transition animations during playback. Displays performability information.

### Tools
Displays hypothetical changes on the drill chart and then applies them to the performer model. Tools can be configured and changed with the GUI and by interacting with graphics on the chart.

### Playback
Playback provides navigation through time. It allows the visualization of the drill in realtime and in time with music. 

## Functionality
### GUI

### Performers

### Editor

### Tools
__Select a tool__
A tool is chosen by selecting a button from the GUI. When the tool is chosen a menu appears containing every parameter for the tool. Handles appear on the drill chart as well as a preview of the where performers being placed. Tools start with default values.

__Using a tool__
By changing the parameters, either with the GUI menu or the handles on the chart, changes are reflected on the 

### Playback


## Interactions

