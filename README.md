# rating_system
![alt text](https://github.com/AppDevelopment/rating_system/blob/master/screenshots/IMG_0024.PNG)

## Description
Flutter Plugin for Requesting and Writing Reviews in Google Play and the App Store. Apps must be published for store detection to function correctly. Android only supports navigating to Store Listing in Google Play.

## Installing

```
rating_system:
    git:
      url: git://github.com/AppDevelopment/rating_system
```
## Import
```
import 'package:rating_system/rating_system.dart';
```

## How To Use
The App ID must match the App ID in Google Play and iTunes Connect. This can be configured in the Info.plist on iOS and app/build.gradle on Android. You will use this App ID for services like Firebase, Admob and app publishing. 

#### Android
Navigates to Store Listing in Google Play

#### iOS
For Requesting Reviews it is managed by Apple. You can invoke the code on page load and if the user has "rate in apps" enabled Apple will display the review request pop up. 

In debug mode it will always display. 

This is the required method for requesting reviews after iOS 10.3.

```
import 'dart:io';
import 'package:rating_system/rating_system.dart';
import 'package:flutter/material.dart';

  @override
  void initState() {
    super.initState();
    if (Platform.isIOS) {
      RatingSystem.requestReview.then((onValue) {
        print(onValue);
      });
    }
  }
```

## Example

```
import 'package:rating_system/rating_system.dart';
import 'package:flutter/material.dart';

void main() => runApp(new MyApp());

class MyApp extends StatefulWidget {
  @override
  _MyAppState createState() => new _MyAppState();
}

class _MyAppState extends State<MyApp> {
  @override
  initState() {
    super.initState();
    RatingSystem.getAppID.then((onValue) {
      setState(() {
        appID = onValue;
      });
      print("App ID" + appID);
    });
  }

  String appID = "";
  String output = "";

  @override
  Widget build(BuildContext context) {
    return new MaterialApp(
      home: new Scaffold(
        appBar: new AppBar(
          title: new Text('Rating System'),
        ),
        body: new SingleChildScrollView(
          child: new ListBody(
            children: <Widget>[
              new Container(height: 40.0),
              new ListTile(
                leading: new Icon(Icons.info),
                title: new Text('App ID'),
                subtitle: new Text(appID),
                onTap: () {
                  RatingSystem.getAppID.then((onValue) {
                    setState(() {
                      output = onValue;
                    });
                    print(onValue);
                  });
                },
              ),
              new Divider(height: 20.0),
              new ListTile(
                leading: new Icon(Icons.shop),
                title: new Text('View Store Page'),
                onTap: () {
                  RatingSystem.storeListing.then((onValue) {
                    setState(() {
                      output = onValue;
                    });
                    print(onValue);
                  });
                },
              ),
              new Divider(height: 20.0),
              new ListTile(
                leading: new Icon(Icons.star),
                title: new Text('Request Review'),
                onTap: () {
                  RatingSystem.requestReview.then((onValue) {
                    setState(() {
                      output = onValue;
                    });
                    print(onValue);
                  });
                },
              ),
              new Divider(height: 20.0),
              new ListTile(
                leading: new Icon(Icons.note_add),
                title: new Text('Write a New Review'),
                onTap: () {
                  RatingSystem.writeReview.then((onValue) {
                    setState(() {
                      output = onValue;
                    });
                    print(onValue);
                  });
                },
              ),
              new Divider(height: 20.0),
              new ListTile(title: new Text(output)),
            ],
          ),
        ),
      ),
    );
  }
}
```

# PR Merge: 2026-07-27 09:18:08
