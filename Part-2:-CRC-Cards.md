# User Level Classes
## Entrant
| Responsibilities | Collaborators |
| :--- | :--- |
| Join/leave waiting lists | Events |
| Maintain basic profile (name, email, phone) | Invitation |
| Accept/decline invitations | Rejection |
| View events & history | Notification |
| Delete profile from system | Event |


## Organizer
| Responsibilities | Collaborators |
| :--- | :--- |
| Create/update events | Event |
| Set registration window & capacity | Notification |
| Run lottery and replacements |  |
| View entrants/selected/cancelled |  |
| Send announcements |   |
| Upload and update event posters|  |
| Generate QR code |  |
| Enable/disable geolocation requirement |  |
| Limit number of entrants allowed to join|    |
| Cancel unresponsive entrants|   |
| Export final list of entrants|   |

## Administrator
| Responsibilities | Collaborators |
| :--- | :--- |
| Remove events/profiles/images | Events |
| Browse & audit content | Entrant |
| Enforce policy | Organizer |
| Review all notifications sent by organizers | Notification |
| Oversee user deletion and moderation actions |  |

# Domain Classes

## Events
| Responsibilities | Collaborators |
| :--- | :--- |
| Hold Event Details (title, capacity, dates/times, location, Entrant lists) | Organizer | 
| Edit Event Details | Entrant | 
| Manage capacity and expose open/close window | Notification |
| Track entrant participation and cancellation | Deadline |
| Do lottery | |



# Process & Logic Classes

## Invitation
| Responsibilities | Collaborators |
| :--- | :--- |
| Sign up or decline invite | Entrant |
| Represent winning lottery | Events |
|  | NotificationService |

## Rejection
| Responsibilities | Collaborators |
| :--- | :--- |
| Represent losing lottery | Entrant |
| | Events |
|  | Notification |


## Notification
| Responsibilities | Collaborators |
| :--- | :--- |
| Notify winners/losers & cohorts | Entrant |
| Respect opt-out preferences | Organizer |
| Send cancellation and reminder messages | Administrator |


## DeadLine
| Responsibilities | Collaborators |
| :--- | :--- |
| Track time window(Expire date) | Event |
| Notify LotteryServce | Entrant |


