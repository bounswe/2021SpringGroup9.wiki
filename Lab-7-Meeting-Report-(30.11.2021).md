**Time: 15.00 - 17.05**

**Attendance:**
-   Mert Alkan
-   Ahmet Melih Aydoğdu
-   Zehranaz Canfes
-   Mustafa Emir Çolak
-   Ömer Barış Erkek
-   Melih Özcan
-   Ahmet İbrahim Şentürk
-   Niyazi Ülke


**Where: Zoom**

## Agenda
1. Discuss the discovery page.
2. How will the authentication be done.
3. What fields should the model for a user have.
4. How the time should be represented.


## Discussion
1. Clarified some points about the implementation of the discovery page according to what the instructors had said.
2. We discussed that JWT should be used for authentication.
3. We discussed how the time should be represented.


## Decisions
1. Jwt will be used for authentication.
2. The model for a user is set, so the communication between frontend, android and backend will be smoother.
3. Location tab of create post page should have a map instead of names.
4. Djoser will be used in the backend for authentication.
5. A location is represented with latitude, longitude and a name.
6. Time will be represented like this:
Time, day or month information may be omitted and the information types will be ordered like this: 1-Time, 2-Day, 3-Month, 4-Year. If a higher ordered type of date is omitted the lower ordered ones has to be omitted as well. (I.e only year or year and month or year and month and day or all of them)

For the dates that are not omitted either an interval or a point will be specified. 

Example dates:
- Year: 1982, Month: 09 to 11, Day and time is omitted. (The fall of 1982)
- Year: 2021, Month: 11, Day: 30, Time 17.00 to 17:30 (The date this report is written)
- Year: 1990, Month: 01 to 04, Day 01 to 30, Time: 16.00 to 18.00 (In the winter of 1990 I was playing snowball with my friends after school)





## Common Tasks
| Assignee(s)| Task | Deadline |
|------------------|----------------------------------|----------------------------------|
|_Each team member_|Each team continues implementation according to the plan and what we discussed in this meeting.| Until the next meeting (07.12.2021)|

## Personal Tasks
| Assignee(s)| Task |Deadline |
|------------------|----------------------------------|----------------------------------|
|_Ahmet İbrahim Şentürk_, _Mustafa Emir Çolak_, _Ömer Barış Erkek_|Add some information about the technologies used for the frontend to the wiki|07.12.2021|
|_Ahmet Melih Aydoğdu_, _Mert Alkan_, _Zehranaz Canfes_|Add some information about the technologies used for the backend to the wiki|07.12.2021|
|_Melih Özcan_, _Niyazi Ülke_|Add some information about the technologies used for android to the wiki|07.12.2021|
