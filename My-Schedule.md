# Structure
1. Calendar View
<img src=https://user-images.githubusercontent.com/87642253/174280744-524b7443-5c34-42db-95f6-7957c66883fb.png width="200">

2. Settings (to manage the subscribed courses)
<img src=https://user-images.githubusercontent.com/87642253/174281088-0fe0a9ea-ccc7-4454-9dc8-501dc5547782.png width="200">

3. Dialog in Settings (to add new courses to subscription)
<img src=https://user-images.githubusercontent.com/87642253/174281216-e1f19289-743e-4b18-bd83-c63c844bd693.png width="200">


# EventSeries vs. EventSet
From the API ([example My Schedule API Call](https://stundenplanung.eah-jena.de/api/mobileapp/v1/pos/D33590B4EA59CB23A68AF0FEA1B31685)), we get a map of EventSets. Each EventSet has a title, e.g. "AO(BA)Opto I/P I/02.4", and an ID (acitvityId). Furthermore, it stores a set of dates (incl. time) and corresponding information like participating study groups, location, staff, etc. for the whole set of events.
<img src=https://user-images.githubusercontent.com/87642253/174265487-36a931dc-0dfd-4ff1-bb2d-9262d49692e9.png width="400"> 

An EventSeries is also a set of events. Whereas an EventSet contains events belonging to the same activityId (meaning they have the same event title), an EventSeries contains events belonging to the same "course". This means that the EventSets "AO(BA)Phy/T/01.1", "AO(BA)Phy/T/01.2" and "AO(BA)Phy/T/01.3" (click [here](https://github.com/avinotec/Stundenplaner.FHE_EAH/wiki/Composition-of-event-titles) to see how event titles are composed) will be merged together into one EventSeries. 

To determine the "course" of an event/EventSet, we strip the event title by cutting away the "." and all numbers after it, leading to "AO(BA)Phy/T/01" as 
 title of the corresponding EventSeries in the example above. Thus, an EventSeries comprises multiple activity IDs.