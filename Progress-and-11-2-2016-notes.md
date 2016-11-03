##Progress

* We have a user pool `HoverboardUsers` set up. This Handles authenticated users that sign up via email and a phone number 
* We have a Federated identity pool `HoverboardUsers`. This handles unauthenticated users and authenticated users from Facebook, Twitter, etc..
* An app that can sign up user via email/phone, stores users into `HoverboardUsers` user pool and identity pool. 

##User's Story

####This is the initial user story
* Sign up owner (Cognito AWS)
* Sign in into to app
* User gets access to S3/DynamoDB, where `Metrics` are stored.
* Search for `Anomalies` such as `Average speed`, `Power`, `Curent`, `Weight` etc...
* Store user preferences such as `Device Name`, `Device Color`, etc... into Cognito.

##Things to do (near term)
* Store the following user preferences `ForceSumThreshold`, `ColorThemeName`, `HoverBoardColorTheme` `HoverBoardName`, `UserSpeedLimit`, `HoverBoardLocked`, `HoverBoardSoundTheme`, `HoverBoardDisplayOption`, `HoverBoardSecurityCode`, `ForceSumThreshold`, `DisplayOptionName`, and `SoundThemeName` into Cognito's user pool.

* Setup API Gateway and S3/DynamoDB to handle generated object somewhat similar to what we expect from the Hoverboard. Set up the following 4 functions `SaveTurnsStata(Turn Stats)`, `InitHoverboard(Hoverboard config)`, `TamperCheck(Components)`, and `TripReport(Trip Stats)` in API Gateway

* S3 vs DynamoDB

* User Preferences associated with Cognito

* Role IAM setup S3/DynamoDB















