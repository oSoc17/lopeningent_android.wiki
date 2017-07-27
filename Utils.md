## Description

The Utils class was an existing part of the android project. This class contains various methods that are used through the project.

## Changes

We added a method  `PostRequest()` to handle make a generic way of communicating our server.  This method has two strings as parameters, one is the url and one is the body of the request. The method returns a `JSONObject`. If the connection failed this `JSONObject` will be null.

## Uses

This static method is used in the `RatingTransmitter`, the [`ServerStorage`](https://github.com/oSoc17/lopeningent_android/wiki/ServerStorage), the `RouteProvider`, the [`GuiController`](https://github.com/oSoc17/lopeningent_android/wiki/Dynamic-POI-tags) and the `PreRunningFragment` class.