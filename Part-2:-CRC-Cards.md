# User Level Classes
## Entrant
| Responsibilities | Collaborators |
| :--- | :--- |
| Join/leave waiting lists | Events |
| Maintain basic profile (name, email, phone) | WaitingList |
| Accept/decline invitations | Invitation |
| View events & history | NotificationService |
| Scan QR to open event | Registration |
|    | CheckIn |


## Organizer
| Responsibilities | Collaborators |
| :--- | :--- |
| Create/update events | Events |
| Set registration window & capacity | WaitingList |
| Run lottery and replacements | LotteryService |
| View entrants/selected/cancelled | NotificationService |
| Send announcements |  Registration |
|     | CheckIn |

## Administrator
| Responsibilities | Collaborators |
| :--- | :--- |
| Remove events/profiles/images | Events |
| Browse & audit content | Entrant |
| Enforce policy | Organizer |
|  | NotificationService |
|  | Policy |

# Domain Classes

## Events
| Responsibilities | Collaborators |
| :--- | :--- |
| Hold Event Details (title, capacity, dates/times, location, accessibility notes) | Organizer | 
| Show Current Status | WaitList | 
| Manage capacity and expose open/close window | NotificationService |


## WaitingList
| Responsibilities | Collaborators |
| :--- | :--- |
| Track interested entrants | Events |
| Provide entrant count | Entrant |
|  | LotteryService |
|   | Policy |

## Registration
| Responsibilities | Collaborators |
| :--- | :--- |
| Represent confirmed reservation | Invitation
| Release spots and trigger alternative when cancelled| Events
|          | LotteryService|
|           | NotificationService|

# Process & Logic Classes

## LotteryService
| Responsibilities | Collaborators |
| :--- | :--- |
| Randomly select N entrants | WaitingList |
| Draw replacements on decline/expire | Invitation |
|  | NotificationService |
|   | Events |
| | DeadLine |
|   | Policy |
|   | Registration |


## Invitation
| Responsibilities | Collaborators |
| :--- | :--- |
| Represent offer (pending/accepted/declined/expired) | Entrant |
| Set response deadline | Events |
|  | LotteryService |
|  | NotificationService |
|  | Deadline |
|   | Registration |


## NotificationService
| Responsibilities | Collaborators |
| :--- | :--- |
| Notify winners/losers & cohorts | Entrant |
| Respect opt-out preferences | Organizer |
|  | Administrator |
|  | DeadLine |
|   | Registration |

## Policy
| Responsibilities | Collaborators |
| :--- | :--- |
| Validate entry (age, residency, prerequisites, other accommodations) | Events |
| Enforce constraints | WaitingList |
| Provide filters to WaitingList and LotteryService | LotteryService
|   | Entrant |


## DeadLine
| Responsibilities | Collaborators |
| :--- | :--- |
| Track time window(Expire date) | Invitation |
| Notify LotteryServce | LotteryService |
|         | NotificationService |

## CheckIn
| Responsibilities | Collaborators |
| :--- | :--- |
| Generate QR Code | Events |
| Timestamp attendance | Registration |
