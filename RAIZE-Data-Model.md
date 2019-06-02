The data model is created with NoSQL Mongodb approach in mind, please clarify your doubts before assuming anything. Thank you.

> PS. This is not the ViewModel and actual data model stored in the database, do not use this when trying to deserialize object in the client app/program.

**Group data model**

| Key  | Type | Description |
|--|--|--|
| id | ObjectId | Unique identifier for a group |
| title | string | Title of the group |
| source | string | Identifier to track from where the group is fetched, example: meetup.com, eventbrite.com etc. |
| location | Location Json Object | Location of the group (null if not available from the provider |
| events | Event Json Array | Collection of events per group |
| lastUpdatedOn | dateTime | Date time when the model of the group was last updated |
| isActive | boolean | disable a group if no more active on RAIZE |

**Location data model**

| Key  | Type | Description |
|--|--|--|
| city | string | city where the group belongs to |
| country | string | country where the group belongs to |

**Example Json**


```
[
    id:objectid,
    title:string,
    source:string,
    location:
    {
            City:string,
            country:string
    },
    events:
    [
        ...
    ],
    lastUpdatedOn:datetime,
    isactive:boolean
]
```


**Event data model**

| Key  | Type | Description |
|--|--|--|
| id | ObjectId | Unique identifier for an event |
| banner | string | Banner image url for the event (null if not available) |
| title | string | Title of the event |
| description | string | Description for the event (null if not available) |
| hosts | Host Json Array | Collection of hosts organising an event|
| attendees | Attendee Json Array | Collection of attendees participating in an event |
| venue | Venue Json Object | Venue of an event |
| duration | Duration Json Object | Start Date/Time and End Date/Time of the event
| isActive | boolean | disable an event if no more active on RAIZE |

**Host data model**

| Key  | Type | Description |
|--|--|--|
| fullname | string | Full name of the host |
| email | string | email of the host |

**Attendee data model**

| Key  | Type | Description |
|--|--|--|
| fullname | string | Full name of the host |
| email | string | email of the host |
| state | AttendeeState Json Array | collection of states for an Attendee as per RSVP or host actions |

**AttendeeState data model**

| Key  | Type | Description |
|--|--|--|
| value | string | A valid state for an attendee can be either of: _**Yes**_, _**Invited**_, **_Declined_**, _**Present**_, _**Blacklisted**_ |
| updatedOn | date time | date time when the state was updated |

**Venue data model**

| Key  | Type | Description |
|--|--|--|
| address | string | Address of the venue |
| city | string | City of the venue |
| state | string | State of the venue |
| country | string | Country of the venue |
| pinCode | numeric | Pin code of the venue address |

**Duration data model**

| Key  | Type | Description |
|--|--|--|
| start | Json object | Start date/time of an event |
| end | Json object | End date/time of an event |

**Start/End data model**
| Key  | Type | Description |
|--|--|--|
| date | datetime | Start/End date of an event |
| time | time | Start/End time of an event |

**Example Json**


```
{ 
    id:objectid, 
    banner:string, 
    title:string, 
    description:string, 
    hosts:
    [ 
        fullname:string, 
        email:string 
    ], 
    attendees:
    [ 
        fullname:string, 
        email:string, 
        state:
        [ 
            { 
                value:string,
                updateOn:datetime 
            } 
        ] 
    ], 
    venue:
    { 
        address:string, 
        city:string, 
        state:string, 
        country:string, 
        pincode:numeric 
    }, 
    duration:
    { 
        start:
        { 
            date:datetime, 
            time:time 
        }, 
        end:
        { 
            date:datetime, 
            time:time 
        } 
    }, 
    isactive:boolean 
}
```

**Valid state values for Attendee**

* Yes: state as yes set by the attendee
* Invited: state set by the host
* Declined: state set by host when updated by the attendee
* Present: state set after scanning by the App
* Blacklisted: state set by the system if the attendee is invited and remains absent for 3+ events consequently