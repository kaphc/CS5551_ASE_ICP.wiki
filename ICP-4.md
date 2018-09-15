## Android Translator
### Introduction
Created a android application to translate given word from any language to any language.
### Objectives
* To make login activity with our name and password. 
* Create a translate activity so that the user will be able to select any two of the available languages (one as his source and the other as his target) using [Yandex Translate](https://translate.yandex.com/developers).
* To create a logout button in translate page to direct activity to login page.
### Design and Implementation
* Created source access keys Yandex Translate.
* Designed a login page to get user name and password from the user.
* Redirected the page to translate page when credentials are correct.
* Designed a translate page to get input language name, target language name and text to be converted. Using [Yandex Translate](https://translate.yandex.com/developers) the translated text is shown to the user.
* In addition, added logout functionality to direct translate page to login page 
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