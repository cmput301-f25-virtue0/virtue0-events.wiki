# User Level Classes
## Entrant
| Responsibilities | Collaborators |
| :--- | :--- |
| Join/leave waiting lists | Events |
| Maintain basic profile (name, email, phone) | WaitingList |
| Accept/decline invitations | Invitation |
| View events & history | NotificationService |
| Scan QR to open event | Registration |
| Delete profile from system  | CheckIn |
| Sign up for event directly from event details |  |
| Scan promotional QR |  |


## Organizer
| Responsibilities | Collaborators |
| :--- | :--- |
| Create/update events | Events |
| Set registration window & capacity | WaitingList |
| Run lottery and replacements | LotteryService |
| View entrants/selected/cancelled | NotificationService |
| Send announcements |  Registration |
| Upload and update event posters| CheckIn |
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
| Review all notifications sent by organizers | NotificationService |
| Oversee user deletion and moderation actions | Policy |

# Domain Classes

## Events
| Responsibilities | Collaborators |
| :--- | :--- |
| Hold Event Details (title, capacity, dates/times, location, accessibility notes) | Organizer | 
| Show Current Status | WaitList | 
| Manage capacity and expose open/close window | NotificationService |
| Track entrant participation and cancellation | Policy |
| Show guidelines for lottery selection | Registration |
|      | CheckIn |



# Process & Logic Classes

## Invitation
| Responsibilities | Collaborators |
| :--- | :--- |
| Represent offer (pending/accepted/declined/expired) | Entrant |
| Set response deadline | Events |
|  | LotteryService |
|  | NotificationService |
|  | Deadline |
|   | Registration |


## Notification
| Responsibilities | Collaborators |
| :--- | :--- |
| Notify winners/losers & cohorts | Entrant |
| Respect opt-out preferences | Organizer |
| Send cancellation and reminder messages | Administrator |
|  | DeadLine |
|   | Registration |


## DeadLine
| Responsibilities | Collaborators |
| :--- | :--- |
| Track time window(Expire date) | Invitation |
| Notify LotteryServce | LotteryService |
|         | NotificationService |


