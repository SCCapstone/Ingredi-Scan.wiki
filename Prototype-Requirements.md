1.  App is built with Xamarin Studio and can be deployed to Android devices. Any user with an Android device will be able to install the app from the Google Play store and use it on their phone.

2.  App is connected to 'spoonacular' API and communicates with restful HTTP calls. User can search for recipes by manual entry or by scanning an ingredient with the scanner.

3.  Food data saved in JSON format locally. User can retrieve saved recipes for later use. 

4.  Scanning will be handled by ZebraXing library, which will then query the Spoonacular API that then will handle UPC codes. This allows the user to quickly scan the barcodes of items without having to leave the app.

5.  Everyone on team can compile and edit code locally and deploy to over one android device on the team. 

6.  Login will be handled via Google Authorization system and user data will be saved using Firebase. A user a will have a profile that stores their personal settings and saved recipes, so that the account can be used from different devices.