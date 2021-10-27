# Welcome to SymphonieFx
(c) Patrick Meng 2021, mpdevoo(at)gmail.com

SymphonieFx is a JavaFx implementation of Symphonie developed in the 90s for Amiga Computers. You use it for composing songs based on samples and vst instruments. At that time samples and therefore songs have been very small compared to rendered songs which have been huge. Today the opposite is the case: Samples or Vst instruments are huge and rendered songs are small.

This is work in progress. Loading of SymMods works pretty well already. Rendering of songs, too. Editing is in alpha stage. 

This is a remake of the old Java sourcecode from 2005 which used Java Swing as ui framework. This new release has the complete frontend replaced with JavaFx. Loading and saving of songs has also been completely rewritten from scratch now using XML as song format and Zip as song container format. By using zip as container you have direct access to all song components without the need to e.g. extract samples.



## Features
* 64 Voices
* Dsp
* Audio Rendering as 16 Bit Wav or 24 Bit Flac
* VST 2.x instrument support https://github.com/patricklyte/SymphonieFx/wiki/VST-Support

## Technologies
* Java 1.8+
* JavaFx
* Zip/Xml as Fileformat

## Screenshots

![View with Scopes](https://github.com/patricklyte/SymphonieFx/blob/master/pics/Symphonie-Screenshot-Scope.PNG)

![Track View](https://github.com/patricklyte/SymphonieFx/blob/master/pics/Symphonie-Screenshot-Tracks.PNG)


## Smooth Audio Output
For smooth audio output you possibly have to highen the task prority in taskmanager/details (Windows)


