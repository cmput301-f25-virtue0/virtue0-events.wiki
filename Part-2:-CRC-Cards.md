## Events

| Responsibilities | Collaborators |
| :--- | :--- |
| Hold Event Details (title, capacity, dates/times, location, accessibility notes) | Organizer | 
| Show Current Status | WaitList | 
| Show QR code | NotificationService |

## Entrant
| Responsibilities | Collaborators |
| :--- | :--- |
| Join/leave waiting lists | Event |
| Maintain basic profile (name, email, phone) | WaitingList |
| Accept/decline invitations | Invitation |
| View events & history | NotificationService |
| Scan QR to open event |  |

## Organizer
| Responsibilities | Collaborators |
| :--- | :--- |
| Create/update events | Event |
| Set registration window & capacity | WaitingList |
| Run lottery and replacements | LotteryService |
| View entrants/selected/cancelled | NotificationService |
| Send announcements |  |

## Administrator
| Responsibilities | Collaborators |
| :--- | :--- |
| Remove events/profiles/images | Event |
| Browse & audit content | Entrant |
| Enforce policy | Organizer |
|  | NotificationService |


## WaitingList
| Responsibilities | Collaborators |
| :--- | :--- |
| Track interested entrants | Event |
| Provide entrant count | Entrant |
|  | LotteryService |


## LotteryService
| Responsibilities | Collaborators |
| :--- | :--- |
| Randomly select N entrants | WaitingList |
| Draw replacements on decline/expire | Invitation |
|  | NotificationService |


## Invitation
| Responsibilities | Collaborators |
| :--- | :--- |
| Represent offer (pending/accepted/declined/expired) | Entrant |
| Set response deadline | Event |
|  | LotteryService |
|  | NotificationService |


## NotificationService
| Responsibilities | Collaborators |
| :--- | :--- |
| Notify winners/losers & cohorts | Entrant |
| Respect opt-out preferences | Organizer |
|  | Administrator |