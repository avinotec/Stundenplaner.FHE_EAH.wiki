# Fetch Study Programs, Semester and Study Groups
[https://stundenplanung.eah-jena.de/api/mobileapp/v1/studentset/list](https://stundenplanung.eah-jena.de/api/mobileapp/v1/studentset/list)

Response in JSON:   
<img src=https://user-images.githubusercontent.com/87642253/174271913-41dab55d-296e-48e8-bae6-f2499e687509.png height="500">

# Fetch Timetable
A timetable is determined by its study group (in german called "Set"). Thus, the study group id has to be specified in the API request. Note that this is an internal ID, not the former SPLUS ID.

[https://stundenplanung.eah-jena.de/api/mobileapp/v1/studentset/{id}/detail](https://stundenplanung.eah-jena.de/api/mobileapp/v1/studentset/067F04BB255240A61F44C48A30D44A96/detail)

Response in JSON, collapsed (left) and partionally extended (right):   
<img src=https://user-images.githubusercontent.com/87642253/174274815-513336bb-83a9-4915-9071-c87d7b6ece9a.png width="700">

# Fetch Events for My Schedule Composition
For composition of My Schedule, the user can request all timetable events of a whole semester to subscribe them. The semester is specified by its id (called "pos id")

[https://stundenplanung.eah-jena.de/api/mobileapp/v1/pos/{posId}](https://stundenplanung.eah-jena.de/api/mobileapp/v1/pos/D33590B4EA59CB23A68AF0FEA1B31685)

Response in JSON, collapsed (left) and partionally extended (right):   
<img src=https://user-images.githubusercontent.com/87642253/174270257-89547d2d-f9bc-469a-862d-5d334367358e.png width="700">

# Fetch Canteen
First, the available canteens are fetched to get the canteen IDs.
[http://app.fh-erfurt.de:8080/fheapp/api/eah/canteens/ ](http://app.fh-erfurt.de:8080/fheapp/api/eah/canteens/ )

Response in JSON:   
<img src=https://user-images.githubusercontent.com/87642253/174275533-31994966-481d-482f-b377-b01d0502d060.png height="500">

Second, the menu of a canteen can be fetched. Note that the information is provided by the Hochschule Erfurt by parsing the canteen's website.   
[http://app.fh-erfurt.de:8080/fheapp/api/eah/canteens/{canteenId}](http://app.fh-erfurt.de:8080/fheapp/api/eah/canteens/58)

Response in JSON containing all future menus in a list (s. right) and thus have to be processed and filtered in the app:   
<img src=https://user-images.githubusercontent.com/87642253/174276943-837c40c9-7bea-4e26-ae5b-a59e5e9087f6.png width="700">

# Fetch Weather Data from EAH Weather Station
[http://app.fh-erfurt.de:8080/fheapp/api/eah/weather](http://app.fh-erfurt.de:8080/fheapp/api/eah/weather)

<img src=https://user-images.githubusercontent.com/87642253/174277665-4ef63193-ebeb-47ec-8560-eb6b10e2aefd.png width="300">

# Fetch My Schedule Updates
Events are fetched by module. For each module id, the event sets of the module are fetched via [https://stundenplanung.eah-jena.de/api/mobileapp/v1/module/{id}](https://stundenplanung.eah-jena.de/api/mobileapp/v1/module/B10658B3A08B4D07E0E8367466D55492). Data of the event sets are then processed and compared to the local event sets of th subscribed event series' to detect changes.

### Frontend
The module IDs are collected from the subscribed event series'.

### Backend
In order to detect changes for all app user, all available module IDs are fetched by [https://stundenplanung.eah-jena.de/api/mobileapp/v1/module](https://stundenplanung.eah-jena.de/api/mobileapp/v1/module).<br>   
To not spend unnecessary ressources, data of the fetched event sets are not compared in detail, only the checksum of the event set's data fetched in [https://stundenplanung.eah-jena.de/api/mobileapp/v1/module/{id}](https://stundenplanung.eah-jena.de/api/mobileapp/v1/module/B10658B3A08B4D07E0E8367466D55492) is used.

# Notes EAH API
*Ansprechpartner* <br>
Carsten: Ansprechpartner EAH-Server (Stand 2022) <br>
Katja Morgner-Pohl: Datenbank, Technik hinter dem Stundenplan

*Dokumentation*
[Dokumentation und bestehende API Requests](https://stundenplanung.eah-jena.de/api#/)

