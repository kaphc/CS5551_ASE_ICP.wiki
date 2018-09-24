## Maps
### Introduction
Created a android application to display user's current location with a marker and its coordinate details(latitude and longitude).
### Objectives
* To display user's location.
* To add marker on user's location.
* To display latitude and longitude value of user's location.
### Design and Implementation
* Created keys for [Maps SDK for Android](https://console.developers.google.com/apis/library/maps-android-backend.googleapis.com?id=01d8f5af-dc9a-4b12-af6f-37029d8e3e71&project=android-maps-places) in [google console](https://console.developers.google.com/apis/library?project=android-maps-places). Created keys are then added as meta-data.
```
<meta-data
android:name="com.google.android.geo.API_KEY"
android:value="YOUR_API_KEY" />

<meta-data
android:name="com.google.android.gms.version"
android:value="@integer/google_play_services_version" />
```
* Added Internet and all other [permissions](https://developers.google.com/maps/documentation/android-sdk/location) related to locations. 
```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```
* Used location service to find user's current location where and move camera to that latitude and longitude with a zoom value of 15f.
```
private void getDeviceLocation() {
        Log.d(TAG, "getDeviceLocation(): getting device current loction");
        mFusedLocationProviderClient = LocationServices.getFusedLocationProviderClient(this);
        try {
            if (mlocationPermission) {
                Task location = mFusedLocationProviderClient.getLastLocation();
                location.addOnCompleteListener(new OnCompleteListener() {
                    @Override
                    public void onComplete(@NonNull Task task) {
                        if (task.isSuccessful()) {
                            Log.d(TAG, "onComplete() : foundlocation");
                            Location currentLocation = (Location) task.getResult();
                            moveCamera(new LatLng(currentLocation.getLatitude(), currentLocation.getLongitude()), DEFAULT_ZOOM);
                        } else {
                            Log.d(TAG, "onComplete() : unable to loacte current location");
                            Toast.makeText(MapActivity.this, "unable to loacte current location", Toast.LENGTH_SHORT).show();
                        }
                    }
                });
            }
        } catch (SecurityException e) {
            Log.e(TAG, "getDeviceLocation() : SecurityException" + e.getMessage());
        }
    }
```
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-5/documentation/current_location.png)
* Used MarkerOptions to add marker and title to mark the current location and display its latitude and longitude value.
```
MarkerOptions options = new MarkerOptions().position(latLng).title("USER ADDRESS:").snippet("Latitude   : " + latLng.latitude + "\nLongitude: " + latLng.longitude);
mMap.addMarker(options);
TextView textView = (TextView) findViewById(R.id.latlng);
textView.setText("Latitude  : " + latLng.latitude + "\nLongitude: " + latLng.longitude);
```
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-5/documentation/current_location_with_latlng.png)
* Designed a searchbox to search for a new location with autocomplete feature. Referred [here](https://github.com/googlesamples/android-play-places/tree/master/PlaceCompleteAdapter)
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-5/documentation/autocompletion_1.png)
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-5/documentation/autocompletion_2.png)
* Implemented GeoLocate class to locate the location(input from user). 
```
private void geoLocate() {
        Log.d(TAG, "geoLocate(): to locate the input address in google map");
        String searchString = searchtext.getText().toString();
        Geocoder geocoder = new Geocoder(MapActivity.this);
        List<Address> list = new ArrayList<>();
        try {
            list = geocoder.getFromLocationName(searchString, 1);
        } catch (IOException e) {
            e.printStackTrace();
        }
        if (list.size() > 0) {
            Address address = list.get(0);
            moveCamera(new LatLng(address.getLatitude(), address.getLongitude()), DEFAULT_ZOOM);
            Toast.makeText(this, "Showing " + searchString, Toast.LENGTH_SHORT).show();
        }
    }
```
### Screenshots
#### Home Page
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-5/documentation/home.PNG)
#### Current Location with Marker
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-5/documentation/current_location.PNG)
#### Current Location with Latitude and Longitude on Marker
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-5/documentation/current_location_with_latlng.PNG)
#### Auto Completion: Example-1
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-5/documentation/autocompletion_1.PNG)
#### Auto Completion: Example-2
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-5/documentation/autocompletion_2.PNG)
#### User Search Example
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-5/documentation/usersearch.PNG)
#### User Search Result
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-5/documentation/usersearch_with_latlng.PNG)
### Video
Link to code execution - [here](https://youtu.be/2v0PZV3QzTM)
### Conclusion
Thus created a android application to show user's current location and to locate the location from user.