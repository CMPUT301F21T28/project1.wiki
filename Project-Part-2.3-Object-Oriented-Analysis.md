[[images/P2_3_CRC_V2.png]]

CRC Cards Json
```
[
  {
    "name": "Habit",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "",
      "Title",
      "Reason",
      "Start Date",
      "Repeating Days in the Week",
      "Details"
    ],
    "collaborators": [
      "",
      "User",
      "Habit Event"
    ]
  },
  {
    "name": "User",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Add a Friend",
      "Delete a Friend",
      "Friends List",
      "User Information",
      "Login Information"
    ],
    "collaborators": [
      "Habit"
    ]
  },
  {
    "name": "Habit Event",
    "superclasses": "",
    "subclasses": "",
    "type": 2,
    "responsibilities": [
      "Event Details",
      "Images",
      "Description/Comments"
    ],
    "collaborators": [
      "Habit"
    ]
  },
  {
    "name": "HabitList",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Container for Habits"
    ],
    "collaborators": [
      "Habit",
      "User"
    ]
  }
]
```