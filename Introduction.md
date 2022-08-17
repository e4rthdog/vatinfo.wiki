# INTRODUCTION TO VATINFO
> **Disclaimer:** VATINFO uses official VATSIM data for all its datafeeds. _NO PERSONAL_ data whatsoever are stored in the backend.

> **LIVE APPLICATION URL:** https://apps.estassinos.com/vatinfo 

> **Page refreshes every 15 minutes.**


## VATINFO has 4 panels currently. 
All panels can be collapsed by the toggle button on their right side: 



![image](https://user-images.githubusercontent.com/1651764/185203609-3fa8b3e9-9af3-4c1a-bad1-e57ac45fd465.png)

The first time that the page loads get you in the "login" screen. This is not a user/password list, it is rather a `UNIQUE ID` that will hold favorite lists (e.g METARS and MEMBERS). If you give someone the id it means that he can view the same page as you. In fact it is useful when a group of people need to see the same information.
![image](https://user-images.githubusercontent.com/1651764/185207787-cc6e53f1-ff98-4194-a181-3ab491553e73.png)



### EVENTS
---
![image](https://user-images.githubusercontent.com/1651764/185203834-c39a7642-ba71-4a8e-89b6-ee3ae3a1df18.png)

This panel shows today's events (default option), but it can also show wither today's and tomorrow's events, or the events up to 7 days ahead:

![image](https://user-images.githubusercontent.com/1651764/185203761-d6d45f13-2927-4ec3-8eda-5d8324da5bf9.png)

Clicking the title, opens the event page on a new tab.

### TRACKED MEMBERS
---

![image](https://user-images.githubusercontent.com/1651764/185205511-2cf15ba9-27bd-46f0-bec6-b6f77dc2cc5f.png)

The user can select the `Callsigns` or `CIDs` that the panel will show when onlinee

To manage which ones press the `MANAGE` button on the top right:

![image](https://user-images.githubusercontent.com/1651764/185204716-ba747cc8-e72a-42cb-ad5c-7e81c1c503f1.png)

### Valid input:
* A member's CID.
* A members FULL callsign. The panel will search in pilots and ATC for the callsign.
* A _*partial*_ callsign e.g *LG* . The panel will search all ATC ONLY callsigns that START WITH LG (example).

### Button operation:
* **ADD**: Add a term in the list. **NOT PERSISTED**, it will be lost if you leave/refresh the page unless you `SAVE`.
* **REMOVE**: Remove a term from the list. The same happens if you click the red x button besides the term. **NOT PERSISTED**, it will be lost if you leave/refresh the page unless you `SAVE`.
* **CLEAR**: Clear the list. **NOT PERSISTED**, it will be lost if you leave/refresh the page unless you `SAVE`.
* **LOAD:** Loads your saved list from the database. Replaces your current list.
* **SAVE:** Save the current list to the database.

### GENERAL INFO
![image](https://user-images.githubusercontent.com/1651764/185206625-370bd97d-566d-4b44-938e-19314dd21654.png)
The panel shows general connection statistics for the network as well as detailed lists for CTR and APP connections.

### METAR Info
![image](https://user-images.githubusercontent.com/1651764/185206777-2a5f7c3b-4748-4611-89e8-ee2e820d37d5.png)

The panel shows METAR information.

Buttons:
* **GET IT:** Fetch the METAR entered in the input box. You can also press ENTER in the input field.
* **REFRESH:** Manually Refreshes the list.
* **CLEAR:** Clear the list. **NOT PERSISTED**, it will be lost if you leave/refresh the page unless you `SAVE`. You can also remove one item if you click the red x button next to the metar.
* **LOAD:** Loads your saved list from the database. Replaces your current list.
* **SAVE:** Save the current list to the database.




