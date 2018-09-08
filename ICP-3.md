## Nutrition Calculator
### Introduction
Created a single page application to display calories and serving weight for the given food item.
### Objectives
* To make an application using [nutritionix](https://developer.nutritionix.com/) to  display information(calories and serving weight) about the product. 
* To speak out the searched keyword using [watson text to speech API](https://www.ibm.com/watson/services/text-to-speech/).
### Design and Implementation
* Created source access keys for nutrionix and wattson text to speech API.
* Designed a HTML page to get food name from the user. Using my credentials and food name in AngularJS, We got nutritional value, serving weight and made a function to speak out the keyword.
### Screenshots
#### Home Page
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-3/documentation/home_page.PNG)
#### Result Page
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-3/documentation/output_page.PNG)
### Video
Link to code execution - [here](https://youtu.be/hgbbfbp4Tok)
### Code Snapshots
#### index.html
```
<div id="text_box">
    <input type="text" class="form-control" placeholder="Product Name" id="food_name"
           aria-label="Product Name" aria-describedby="basic-addon2">
</div>
<div class="input-group-append" ng-app="food_details" ng-controller="food_details_control"
     id="get_food_details_button">
    <button class="btn btn-outline-secondary" type="button"
            ng-click="getFoodDetails();playProductName()">Search
    </button>
</div>
```
#### index.js
```
angular.module('food_details', []).controller('food_details_control', function ($scope, $http) {
    $scope.getFoodDetails = function () {
        let food_name = document.getElementById("food_name").value;
        // API call to get calories and serving weight from nutrionix
        $http.get('https://api.nutritionix.com/v1_1/search/' + food_name + '?results=0:1&fields=*&appId=a3692a61' +
            '&appKey=0a4ccf5b3457817388938ef3a4ed6a34').then(function (response) {
            $scope.calories = response.data['hits'][0]['fields']['nf_calories'];
            $scope.serving_weight = response.data['hits'][0]['fields']['nf_serving_weight_grams'];
            document.getElementById('calories').innerHTML = $scope.calories;
            document.getElementById('serving_weight').innerHTML = $scope.serving_weight;
            console.log($scope.calories);
            console.log($scope.serving_weight);
        });
        // API call to play searched keyword from watson text to speech
        $scope.playProductName = function () {
            let audio = new Audio();
            audio.src = 'https://stream.watsonplatform.net/text-to-speech/api/v1/synthesize?' +
                'username=f61d1286-72ec-4d67-a0a2-16969a62acac&password=4AmGC8jSSy5G&' +
                'text=you have searched for ' + food_name;
            audio.play();
        }
    }
});
```
### Conclusion
Thus created a single page application to display calories, serving weight and to speak out searched item.