<img src="https://komconsultants.com/wp-content/uploads/2015/04/ATU-Logo-wide.jpg" width="250px"/> <br/>
# Home
_Caolán Maguire edited this page on 23/08/2022_

<hr>

This is the wiki for my mobile applicatoins repeat for ATU 2022 - this is my year 2 end of year repeat project.

For this project I decided to use an open api ( https://galway-bus.apis.ie/ ) to read all the public bus journeys throughout the city and list them on the app along with all the stops each bus route takes. This is to demonstrate my skills at Angular / Ionic mobile app devlopment.

You can find my personal notes on devlopment at the bottom of this page along. If you use this repo please be sure to give me recognition and if you encounter any issues be sure to add them to the issues tab! Happy hacking!

## Get started
* Installing necessary environment
    1. <a href='https://nodejs.org/en/download/'>Install Node.js</a>
    2. <a href='https://docs.npmjs.com/downloading-and-installing-node-js-and-npm'>Ensure you have NPM installed</a>
    3. <a href='https://web.microsoftstream.com/video/d9f0cd3a-12eb-47cc-9dbd-9512cd9002d5?referrer=https:%2F%2Flearnonline.gmit.ie%2F'>Install Angular</a>
* Downloading repo & Launching
    1. `gh repo clone calsickofthis/mobileAppRepeat`
    2. cd into this repo
    3. `npm install`
    4. `ng serve`

## Cordova Plugins used
1. <a href='https://ionicframework.com/docs/native/flashlight'>Flashlight plugin</a>
2. <a href='https://ionicframework.com/docs/native/geolocation'>Geolocation plugin</a>
3. <a href='https://ionicframework.com/docs/native/calendar'>Calender plugin</a>

## 🔧 Technologies & Tools:

![Typescript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Cordova](https://img.shields.io/badge/Cordova-35434F?style=for-the-badge&logo=apache-cordova&logoColor=E8E8E8)
![Ionic](https://img.shields.io/badge/Ionic-3880FF?style=for-the-badge&logo=ionic&logoColor=white)

## Notes

While I am happy with the overall outcome of this project there are a few issues I have with this program:
### Some of the api's entries do not have a title attributed to the bus route
As seen below some bus route entries in the api do not have titles attributed to them - this would be a simple fix in most environments I'm comfortable with using - but I couldn't find a reliable solution in angular  - essentially the solution would be to take the first entry on the bus stop array and the last and concatinate them together with a '-' dash in between them.
![error-1](https://github.com/calsickofthis/mobileAppRepeat/blob/main/screenshots/error-screenshot.PNG)
