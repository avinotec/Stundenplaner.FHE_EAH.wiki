# Fetch Study Programs, Semester and Study Groups

old: [http://app.fh-erfurt.de:8080/fheapp/api/eah/timetable](http://app.fh-erfurt.de:8080/fheapp/api/eah/timetable)

Response in JSON, collapsed (left) and fully extended (right):
![image](https://user-images.githubusercontent.com/87642253/168060504-5078e535-945b-422b-b731-c465e7055b61.png)

neu: [https://stundenplanung.eah-jena.de/api/mobileapp/v1/studentset/list](https://stundenplanung.eah-jena.de/api/mobileapp/v1/studentset/list)

![image](https://user-images.githubusercontent.com/87642253/168062083-634a830d-00d2-4db4-b934-3cd08ff58386.png)

# Fetch Timetable
A timetable is determined by its study group (in german called: Set). Thus, the study group id has to be specified in the API request.

old: [http://app.fh-erfurt.de:8080/fheapp/api/eah/timetable/events?timetableId={splusId}](http://app.fh-erfurt.de:8080/fheapp/api/eah/timetable/events?timetableId=SPLUS4E1511)