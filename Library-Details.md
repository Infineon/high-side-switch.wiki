## Overview
This page should give you a short explanation about the structure of the library as well as the usage of the API. It will explain the concept behind the cross-platform approach and should help to understand the common structure of the library.

## Structure of the library
The library is set up in a way that should make it quite easy to port it to different platforms. This is why the platform abstraction layer (PAL) and the core library are written in a very abstracted way. This helps to define core features that the classes and functions have to cover. Later on the classes and functions can be defined with corresponding low level drivers of the desired platform. Here is a picture of the library structure.

<img src="images/library-structure.png" height="400ptx">

As you can see the platform abstractions layer (PAL) is the basis of the library. Like mentioned above the PAL is written highly abstracted. Therefore, the PAL consists basically only of virtual functions. It defines all necessary classes and functions that are required to represent the PROFET-Shield.

This virtual classes are then used to build a core library for the PROFET. This core library includes two classes. A class of a single high-side-switch as well as a class of the PROFET-Board, which consists of four high-side-switches. This has the advantage that the library could also be used for an single switch in a other application where only a switch is needed instead of the whole board. The structure is shown in the next picture.

<img src="images/profet-structure.png" height="300ptx">

## API
In this section the API of the PROFET is explained in detail. The API is as simplified as possible. Therefore, the library only includes a handful of functions. These functions will now be explained in detail.

The first function is the initialization function of the PROFET-Board.
```cpp
var s = "JavaScript syntax highlighting";
alert(s);
```

