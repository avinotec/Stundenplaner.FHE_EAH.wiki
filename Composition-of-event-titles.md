# How event titles are composed
example: **WI/WIEC(BA)Ma/Ü/04.2**
- _WI/WIEC(BA)_ -> study program (Bachelor)
- _Ma_ -> subject
- _/Ü_ -> training
- _/04_ -> group (e.g. training or practical group  the study group belongs to), i. e. a subset of study groups; usually "01" for lectures
- _.2_ -> entry number (When entering events at different times, each set of entries is enumerated. Thus an entry number usually exists for events with multiple dates in a week or when changes has been added.)

This means an event (ideally) has a persistent naming like "WI/WIEC(BA)Ma/Ü/04.n" or "WI/WIEC(BA)Ma/Ü/04" if no changes or additional dates occured.

_/03.1_ and _/03.2_ correspond to the same set of study groups whereas _/04.1_ is a different one. In the suffix _/03.n_, n specifies a time table change.

There are a lot of abbreviations for different types of event, such as: APL, B, E, Kon, Lehre, mdl. Prfg., P, PL, S, T, V, Ü, Wdh.-Prfg., Wdh.-APL.

### Challenges
Events with different entry numbers differ in their ID. Which means that events belonging to the same event series like a math practise course, can get different IDs. This is why we need to manually merge the events based on their title.

When cutting the event title, e. g. to remove the study program prefix, we need to know the regex pattern to parse. 
- For that it is important to know that the study program prefix contains a "/" if the event is registered for multiple study programs, otherwise not. For example: "WI/WIEC(BA)" vs. "WI(BA)".
- The subject can also contain a "/".