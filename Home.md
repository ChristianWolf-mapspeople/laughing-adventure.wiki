# Introduction

This page contains the formal description of PIPS-SDK 2.0 API: a list of classes
and their public fields and methods which provide the following functionality:
 * automatically downloading location maps from the server;
 * indoor device navigation;
 * building routes between the two or more points within the location;
 * showing advertising notifications.

# PIPS SDK classes with some description

The following API can be used for building your own iOS apps using our
Navigation library.

## PIPS Sdk

**[[Class PIPSSdk|Class-PIPSSdk]]** is the main class of Navigation
library. It contains a list of static functions for initializing library, and
list of functions for getting access to the managers, each of which will provide
different opportunities for working with SDK.

## Managers

**[[Class PIPSLocationListManager|Class-PIPSLocationListManager]]** is used for working with the list of locations.
It provides public function for adding and removing [[PIPSLocationListListener|Class-PIPSLocationListListener]] callback.

**[[Class PIPSLocationManager|Class-PIPSLocationManager]]** is used for working with PIPSLocation. It
loads location, keeps it up to date with the server version, and provides public functions
for adding [[PIPSLocationListener|Class-PIPSLocationListener]] callback and for setting current location.

**[[Class PIPSNavigationManager|Class-PIPSNavigationManager]]** is used for working with position. It provides public functions for starting and stopping log recording, and for adding [[PIPSPositionListener|Class-PIPSPositionListener]] callback which will notify about new position.

**[[Class PIPSRouteManager|Class-PIPSRouteManager]]** is used for working with routes and user position. It depends from NavigationManager and provides public functions for making route, setting target position, adding [[PIPSRouteListener|Class-PIPSRouteListener]] callback which will provide updated paths up to your target point, etc.

**[[Class PIPSZoneManager|Class-PIPSZoneManager]]** is used for working with the zones. It provides public function for adding [[PIPSZoneListener|Class-PIPSZoneListener]] callback which will notify about entering or leaving zones.

**[[Class PIPSNotificationManager|Class-PIPSNotificationManager]]** is used for working with the notifications. It provides public function for adding
[[PIPSNotificationListener|Class-PIPSNotificationListener]] callback which will notify after seeing the beacon with some notification.

**[[Class PIPSMeasurementManager|Class-PIPSMeasurementManager]]** is used for working with the sensors and signals. It contains public functions for adding [[PIPSMeasurementListener|Class-PIPSMeasurementListener]] which will provide  the current signals and sensors data.

**[[Class PIPSLocationEditManager|Class-PIPSLocationEditManager]]** is used for editing [[PIPSLocation|Class-PIPSLocation]] elements and uploading changes to the server. It provides public functions for editing most of the transmitters, uploading changes, and adding [[PIPSLocationEditListener|Class-PIPSLocationEditListener]] callback which will notify about location changes and uploading statuses.

**[[Class PIPSResourceManager|Class-PIPSResourceManager]]** provides public functions for working with the images, user events and files, working with recorded logs.

## Location elements

**[[Class PIPSLocation|Class-PIPSLocation]]** contains location parameters: identifier,
name, version, a list of sublocations, etc.

**[[Class PIPSSublocation|Class-PIPSSublocation]]** contains sublocation parameters:
identifier, name, width, height, list of transmitters of all types, etc.

**[[Class PIPSCategory|Class-PIPSCategory]]** contains category parameters: identifier,
name and image id.

**[[Class PIPSVenue|Class-PIPSVenue]]** contains venue parameters: identifier,
name, major, phone, description, point, etc.

**[[Class PIPSZone|Class-PIPSZone]]** contains zone parameters: identifier,
name, uuid, guid, alias, point, etc.

#### Transmitters

  * **[[Class PIPSBeacon|Class-PIPSBeacon]]** contains beacon parameters: name, major, minor, uuid, power, point, etc.

  * **[[Class PIPSEddystone|Class-PIPSEddystone]]** contains eddystone parameters: name, namespace id, instance id, power, point, etc.

  * **[[Class PIPSWifi|Class-PIPSWifi]]** contains wifi parameters: name, uuid, point, etc.

## Location View classes

**[[Class PIPSLocationView|Class-PIPSLocationView]]** is used for displaying the location and elements on it, for making routes, adding map elements and working with gestures.

**[[Class PIPSCircleMapObject|Class-PIPSCircleMapObject]]** is used for displaying the circle objects on map with different styles.

**[[Class PIPSPolyLineMapObject|Class-PIPSPolyLineMapObject]]** is used for displaying the poly-line objects on map with different styles.

**[[Class PIPSIconMapObject|Class-PIPSIconMapObject]]** is used for displaying the image objects on map with different styles.

## Listeners

**[[PIPSLocationListListener|Class-PIPSLocationListListener]]** is used for notifying user about new [[PIPSLocationInfo|Class-PIPSLocationInfo]] list loaded from server.

**[[PIPSLocationListener|Class-PIPSLocationListener]]** is used for notifying user after successfully setting the [[PIPSLocation|Class-PIPSLocation]].

**[[PIPSPositionListener|Class-PIPSPositionListener]]** is used for notifying user after the [[PIPSPosition|Class-PIPSPosition]] will be changed.

**[[PIPSRouteListener|Class-PIPSRouteListener]]** is used for notifying user after the new [[PIPSRoutePaths|Class-PIPSRoutePath]] will be calculated for the current target point.

**[[PIPSZoneListener|Class-PIPSZoneListener]]** is used for notifying user after the [[PIPSZone|Class-PIPSZone]] will be entered or leaved.

**[[PIPSNotificationListener|Class-PIPSNotificationListener]]** is used for notifying user after the [[PIPSNotification|Class-PIPSNotification]] will be handled from some beacon.

**[[PIPSLocationEditListener|Class-PIPSLocationEditListener]]** is used for notifying user after the [[PIPSLocation|Class-PIPSLocation]] will be changed or its changes will be uploaded.

**[[PIPSMeasurementListener|Class-PIPSMeasurementListener]]** is used for notifying user after the new scanned sensors and signals will be arrived.

**[[PIPSResourceListener|Class-PIPSResourceListener]]** is used for notifying when the image is loaded or failed.

**[[PIPSResourceUploadListener|Class-PIPSResourceUploadListener]]** is used for notifying when the file is loaded to the server or failed.

## Secondary classes

**[[Class PIPSNotification|Class-PIPSNotification]]** contains notification parameters: identifier,
title, content and image id.

**[[Class PIPSPosition|Class-PIPSPosition]]** contains position parameters: identifier,
point, time, list of [[PIPSRoutePaths|Class-PIPSRoutePath]], etc.

**[[Class PIPSSignalMeasurement|Class-PIPSSignalMeasurement]]** contains signal parameters: identifier,
type, rssi and distance.

**[[Class PIPSSensorMeasurement|Class-PIPSSensorMeasurement]]** contains sensor parameters: type and its values.

**[[Class PIPSImage|Class-PIPSImage]]** contains image parameters and could be used for getting Bitmap: data, width, height.

**[[Class PIPSRoutePath|Class-PIPSRoutePath]]** contains route path parameters: length,
list of [[PIPSRouteEvents|Class-PIPSRouteEvent]], list of [[PIPSLocationPoints|Class-PIPSLocationPoint]].

**[[Class PIPSRouteEvent|Class-PIPSRouteEvent]]** contains route event parameters: distance,
value, route event type.

**[[Class PIPSLocationPoint|Class-PIPSLocationPoint]]** contains location point parameters: location id, sublocation id, point.

**[[Class PIPSLocationInfo|Class-PIPSLocationInfo]]** contains location info parameters: identifier, name, version.

**[[Class PIPSBitmapRegionDecoder|Class-PIPSBitmapRegionDecoder]]** is used for getting `UIImage` from bytes array.

# System requirements

Navigation library works on the following iOS devices:
* iOS >= 10.0;
* Support for Bluetooth 4.0 on the device;
* CPU architecture is on of the following: arm, arm64, x86, x86_64.

# Useful links and tutorials

**[[Getting Started|Getting-Started]]** page provides a short guide for starting using Navigation library
in your own applications.
