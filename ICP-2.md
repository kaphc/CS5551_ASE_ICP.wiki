## Weather Report Lab Exercise
### Description
* Created a single page application using bootstrap framework.
* Enabled auto complete feature for input text field using [google maps API](https://developers.google.com/places/web-service/autocomplete).
* Retrieved weather results by hitting [wunderground](https://www.wunderground.com/weather/api/d/docs?d=data/hourly) public API.
### Screenshots
#### Home Page
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-2/documentation/homePage.PNG)
#### Location - Auto Complete
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-2/documentation/locationAutoComplete.PNG)
#### Weather Report Results 
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-2/documentation/weatherResult.PNG)
### Code Snapshots
#### index.html
```
<!DOCTYPE html>
<html lang="en">
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
<script src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY&libraries=places"></script>
<link rel="stylesheet" href="index.css">
<script src="index.js"></script>
<head>
</head>
<body>
<div class="container">
    <div class="page-header">
        <h1>Weather Report</h1>
    </div>
    <form>
        <!--text field to get input from user-->
        <div class="form-group">
            <input type="text" class="form-control" id="location" placeholder="Enter Location">
        </div>
        <!--clickable button to hit API end points-->
        <div ng-app="weather" ng-controller="weatherctrl" id="get-weather-button">
            <button type="button" class="btn btn-primary" ng-click="getWeather()">Get Weather Report</button>
        </div>
    </form>
    <table class="table" id="weather-table">
        <!--table to display weather results from API-->
        <thead>
        <tr id="weather-table-header">
            <th scope="col">Time</th>
            <th scope="col">Temperature</th>
            <th scope="col">Weather Condition</th>
            <th scope="col">Icon</th>
        </tr>
        </thead>
        <tbody>
        </tbody>
    </table>
</div>
</body>
</html>
```
#### index.js
```
$(document).ready(function () {
    let options = {
        types: ['(cities)'],
        componentRestrictions: {country: "usa"}
    };
    let location = document.getElementById("location");
    // feature to add auto complete for input field using google maps API
    new google.maps.places.Autocomplete(location, options);
});

angular.module('weather', []).controller('weatherctrl', function ($scope, $http) {
    $scope.getWeather = function () {
        let location = document.getElementById("location").value;
        // filter location using regex to generate valid parameters for the API call
        let filtered_location = location.replace(/(.*)(, USA)/, '$1');
        let table = document.getElementById("weather-table");
        // API call using get method
        $http.get('http://api.wunderground.com/api/YOUR_API_KEY/hourly/q/' + filtered_location + '/.json').then(function (response) {
            for (let res = 0; res < 5; res++) {
                let weather_result = [];
                let icon_url = '<img src=' + response.data.hourly_forecast[res].icon_url + '>';
                weather_result.push(response.data.hourly_forecast[res].FCTTIME.pretty,
                    response.data.hourly_forecast[res].temp.english,
                    response.data.hourly_forecast[res].condition,
                    icon_url
                );
                // append rows to table
                let row = table.insertRow(res + 1);
                for (let col = 0; col < weather_result.length; col++) {
                    row.insertCell(col).innerHTML = weather_result[col];
                }
            }
        });
    }
});
```