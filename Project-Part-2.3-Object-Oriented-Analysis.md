![CRC Cards V1](https://www.dropbox.com/s/5buzikc8jnl0x9k/P2_3_CRC_V1.png?dl=0)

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
  }
]
```