Welcome to the bryngs_app wiki!
# Overview
## Objectives
Mainly for the application design or as a reference for development.
## Context
Development a App for users who want to send packages quickly and economically, or trip to somewhere with some money allowance by delivering on their way.
## Definitions
Carrier: User who want to trip to somewhere <br>
Sender: User who want to send packages
# App Design
## Architecture
![Architecture Overview](https://github.com/SPACE44/bryngs_app/blob/master/architecture.png)
## Design Considerations
### Local Database
Need local Database?

# Client
## Technology Considerations
### Basic
Framework: Angular 2 + Ionic <br>
Language: Typscript
### Authentication
Using [JWT](https://jwt.io) service
### Asynchronous service
Using rxjs library
### Notification
[Notification Plugin](http://ionicframework.com/docs/native/push) to achieve the receiving notifications on the client.

### Unit Test
* Jasmine <br>
[Jasmine](https://jasmine.github.io) is the most popular framework for testing Angular apps.
* ngMock <br>
The [ngMock](https://docs.angularjs.org/guide/unit-testing#angular-mocks) (angular-mocks) library is required for injecting modules, services and controllers that need to be tested.
* Karma<br>
[Karma](http://karma-runner.github.io/0.13/index.html) is a tool built by the Angular team for running unit tests. It launches a browser, reads the tests from a config file, executes them and shows a report in the terminal.
* Protractor <br>
[Protractor](http://www.protractortest.org/#/) is an end-to-end test framework for AngularJS applications. Protractor runs tests against your application running in a real browser, interacting with it as a user would.

## Data Model
### User

        export class User {
          name: string;
          firstName: string;
          lastName: string;
          phoneNumber: string;
          email: string;
          passportImgUrl: string;
          address: string;
          userType: boolean;
          preferredOriginRadius: number;
          preferredDestinationRadius: number;
          birthDate: string;
          paymentType: string;
        }


### Package

      export class Package {
        name: string;
        decription: string;
        weight: number;
        width: number;
        height: number;
        length: number;
        imgUrl: string;
        payment: number;
        priority: number;
        number: string;
        carryDuration: number;
        originDepot: refer;
        destinationDepot: refer;
        owner: refer;
        courier: refer;
        trip: refer;
      }

### Storage

        export class Storage {
          name: string;
          address: string;
          maxSpaceCapacity: number;
          maxWeightCapacity: number;
          status: number;
        }

### Trip

        export class Trip {
          description: string;
          date: string;
          time: string;
          origin: string;
          destination: string;
          weightCapacity: number;
          spaceCapacity: number;
          carType: string;
          status: number;
          pauseTime: number;
          carrier: refer;
        }

## UI Design
Refer: https://marvelapp.com/project/1888197/
## UI Components
1. User <br>
1.1  as a user i want to register to bryngs
* Frontend: Register page
* Frontend: Button to save user info
* Frontend: Page switch to selected sender home page or courier home page
* Backend: User model definition 
* Backend: register api

1.1.1 i want to input my payment details
* Frontend: Payment page
* Frontend: Radios/Selector for payment type
* Backend: interface of third-party payment SDK

1.1.2 i want to input my personal details
* Frontend: Input for username
* Frontend: Input for password
* Frontend: Input for first name
* Frontend: Input for last name
* Frontend: Input for phone number
* Frontend: Input for email
* Frontend: map/Input for address 
* Frontend: Date/Time picker for personal detail, like birth date
* Frontend: Ranges for personal details, like preferred origin radius, preferred destination radius

1.1.3 i want to enter my personal id card
* Frontend: Image for personal ID card
* Frontend: Input for personal ID Number
* Backend: upload image api

1.2. as a user i want to select whether I am a courier or a sender
* Frontend: Radios/Selector for user type(courier, sender)

1.3. as a user i want to login
* Frontend: Login page
* Frontend: Inputs for username and password
* Frontend: Select to choose as courier or sender
* Frontend: Button to go to register page
* Frontend: Button to login
* Frontend: input verification for username
* Frontend: input verification for password
* Frontend: Auth success, then go to sender home or courier home
* Frontend: Auth fail, then prompt dialog
* Backend: authentication api

1.4. as a user i want to adjust my settings
* Frontend: Setting Page

1.5. as a user i want to edit my profile
* Frontend: Use view layout of register page as sender profile
* Frontend: Button to save sender profile
* Frontend: Button to logout, and go back to login page
* Backend: update sender profile api
* Backend: logout api

2. Depot
* Frontend: Depot Page
* Backend: Depot model definition

2.1. as a user i want to edit my profile
* Frontend: Use view layout of register page as depot profile
* Frontend: Button to save depot profile
* Frontend: Button to logout, and go back to login page
* Backend: update depot profile api
* Backend: logout api

2.2. as a depot i want to accept a package
2.2.1. notification about a offered package
2.3. notification about a offered package

3. Administrator
* Frontend: Administrator Page
3.1. as an administrator i want to manually accept users
3.2. as an administrator i want to manage users
3.3.1. edit
3.3.2. delete
3.3. as an administrator i want to receive notifications for unfulfilled user tasks
3.4. as an administrator i want to communicate with users

4. Courier
* Frontend: Courier Homepage

4.1. B02 as a courier i want to offer a trip
* Frontend: Button to commit
* Backend: offer trip api

4.1.1. B02.1.7 as a courier i want to plan the number of packages
* Frontend: Ranges for the number of packages

4.1.2. B02.1.2 as a courier i want to enter the origin & destination
* Frontend: input for origin & destination 

4.1.3. B02.1.4 as a courier i want to enter the max number of depots
* Frontend: Ranges/input for the number of packages

4.1.4. B02.1.3 as a courier i want to enter earliest & latest departure
* Frontend: Date/Time picker for earliest & latest departure

4.1.5. B02.1.5 as a courier i want to enter the max. distance from my route
* Frontend: Ranges for the max. distance from my route

4.1.6. B02.1.1 as a courier i want to name the trip
* Frontend: input for name of the trip

4.2. B03 as a courier i want to enter a relevant trip
* Frontend: Plan trip page

4.2.1. B03.1 as a courier i want to input origin & destination of a trip
4.2.1.1. B02.1.1 name of trip
* Frontend: input for name of the trip

4.2.1.2. B02.1.2 input origin
* Frontend: input for origin 

4.2.1.3. B02.1.3 input destination
* Frontend: input for destination 

4.2.2. B03.1.4 as a courier i want to be notified for relevant trips
4.2.3. B03.4 as a courier i want to be notified for relevant trips
* Frontend: List for potential package shipments
* Frontend: checkbox for potential package shipments
* Backend: get potential package shipments api
* Backend: select shipments api

4.2.4. B03.2 as a courier i want to input earliest & latest departure
* Frontend: Date/Time picker for earliest & latest departure

4.2.5. B03.3 as a courier i want to input a max. distance from route
* Frontend: Ranges for max. distance from route

4.3. as a carrier i want to enter relevant trips ( i have change B03 from plan a trip to relevant trip as it seemed to be double to me)

4.4. B01 as a courier i want to see a list of my trips
* Frontend: List of Offered Trip
* Frontend: List of Ongoing Trip
* Frontend: List of Finished Trip
* Frontend: Button to go to plan trip page
* Frontend: Button to go to courier profile page
* Backend: Trip model definition
* Backend: get trips by status condition api

4.4.1. B01.1 as a courier i want to see the details of my trip
* Frontend: List of shipments of one trip
* Backend: get shipments of one trip api

4.4.1.1. B01.1.1 as a courier i want to navigate during my trip
* Frontend: Ongoing trip page
* Frontend: map to navigation
* Frontend: View to show information of the trip, like origin, destination, time
* Frontend: List of depot, show the package number
* Frontend: Sublist of package in depot
* Backend: record the trip position api

4.4.1.1.1. B01.1.1.2 as a courier i want to collect a package
* Frontend: Button to pick up package
* Frontend: Status color for every package
* Backend: update package status api
* Backend: update shipment info api

4.4.1.1.2. B01.1.1.3 as a courier i want to dropoff a package
* Frontend: Button to drop off package
* Frontend: Status color for every package
* Backend: update package status api
* Backend: update shipment info api

4.4.1.1.3. B01.1.1.4 as a courier i want to rate the sender
* Frontend: Input and Button to rate the sender
* Backend: update sender rate info api

4.4.1.1.4. B01.1.1.1 as a courier i want to start my trip
* Frontend: Button to start trip
* Backend: update trip status api

5. Sender
* Frontend: Sender Homepage
* Frontend: Button to go to plan package page
* Frontend: Button to go to sender profile page
* Backend: Shipment model definition

5.1. A2 as a sender i want to input a package
* Frontend: Plan package page
* Backend: Package model definition
* Backend: payment api

5.1.1. A2.4 input package size & weight
* Frontend: Ranges for package size
* Frontend: Ranges for package weight

5.1.2. A2.5 input package image
* Frontend: Image for package image

5.1.3. A2.6 input earliest & latest dropoff
* Frontend: Date/Time picker for earliest & latest dropoff

5.1.4. A2.7 select shipment type/ priority
* Frontend: Selector of shipment type/ priority

5.1.5. A2.2 input origin
* Frontend: input for origin address 
* Frontend: Selector of depots for the selected area in a radius
* Frontend: Button to select depot page
* Backend: request the depot lists based on one address api

5.1.6. A2.8 define radius tolerance for dropoff
* Frontend: Ranges for radius tolerance 
* Backend: request the depot lists based on radius tolerance api

5.1.7. A2.1 input a shipment name
* Frontend: input for shipment name

5.1.8. A2.3 input destination
* Frontend: input for origin address 
* Frontend: Selector of depots for the selected area in a radius
* Frontend: Button to select depot page
* Backend: request the depot lists based on one address api

5.1.9. A2.9 confirm shipment
* Frontend: Button to commit
* Backend: commit package api

5.2. as a sender i want to pick a courier
* Frontend: Button to go to select courier page

5.2.1. see courier rating
* Frontend: show rate of the courier
* Backend: get courier infos api

5.2.2. see connected drop-off
* Frontend: show list of the courier drop-off
* Backend: get courier drop-offs api

5.2.3. see latest dropoff time
* Frontend: show the time of every drop-off

5.3. A1 as a sender i want see the status of my shipment
* Frontend: show the status change with color or icon
* Backend: status notification from server

5.3.1. A1.1 see the position of the package on map
* Frontend: Map to show the position of the package
* Backend: position notification from server

5.3.2. A1.2 see the est. time of arrival (eta)
* Frontend: show the estimated time in the trip info
* Backend: estimated time notification from server

5.3.3. A1.3 see the delivery status of shipment
5.3.3.1. receive notifications on delivery status of shipment
* Frontend: show the status change with color or icon
* Backend: status notification from server

5.4. as a sender i have to rate my courier
* Frontend: Input and Button to rate the courier
* Backend: update courier rate info api

5.5. as a sender i want to dropoff a package
* Frontend: status change of the package
* Backend: drop-off package to depot api

5.6. as a user i want to see the list of my shipments
* Frontend: List for shipment record
* Backend: get shipment records api

## UI Logic
 ![UI flow](https://github.com/SPACE44/bryngs_app/blob/master/bryngs_ui_flow.png)

## Business Logic
### User_Service

    public register();
    public loginAsSender();
    public loginAsCourier();
    public loginAsAdministrator();
    public loginAsDepot();
    public logout();
    public getUserInfo();
    public adjustSetting();
    public acceptRegisterRequest();
    public editUserInfo();
    public deleteUser();

### Courier_Service

    public getRelevantTrips();
    public getFinishedTrips();
    public getOfferedTrips();
    public getOngoingTrips();
    public offerTrip();
    public selectPackages();
    public startTrip();
    public navigateTrip();
    public pickupPackage();
    public dropOffPackage();
    public rateSender();

### Sender_Service

    public getShipmentRecords();
    public offerPackage();
    public getPotentialCouriers();
    public selectCourier();
    public getShipmentStatus();
    public dropOffPackage();
    public rateCourier();

### Storage_Service
   
    public acceptStorage();
    public releaseStorage();

### LocalData_Service 

### notifications 
`Suggest to use a scheduled Timer in Frontent to check the status of Backend, and then we don't need this part.`
# Server
## Technology Considerations
### Basic
Framework: Node.js<br>
Database: MongoDb<br>
Language: Javascript
### Tools
[Postman](https://www.getpostman.com): GUI tools for developing the API
### Notification
[Notification Plugin](https://github.com/node-apn/node-apn) to send notifications from our server
### API Test
[Mocha](https://mochajs.org) is a feature-rich JavaScript test framework running on Node.js and in the browser, making asynchronous testing simple and fun.
## Data Schema
![UI flow](https://github.com/SPACE44/bryngs_app/blob/master/data_model.png)
## RESTful API
### Services
1. UserServices
* authentication
* userInfo CRUD

2. TripServices
* trip CRUD

3. PackageServices
* package CRUD

4. DepotServices
* depot CRUD

### Notifications
`Suggest to use a scheduled Timer in Frontent to check the status of Backend, and then we don't need this part.`