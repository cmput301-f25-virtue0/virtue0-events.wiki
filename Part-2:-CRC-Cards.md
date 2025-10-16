## Events

| Responsibilities | Collaborators |
| :--- | :--- |
| Hold Event Details (title, capacity, dates/times, location, accessibility notes) | Organizer | 
| Show Current Status | WaitList | 
| Show QR code | NotificationService |

## Entrant
| Responsibilities | Collaborators |
| :--- | :--- |
| Join/leave waiting lists | Event, WaitingList, Invitation, NotificationService |
| Maintain basic profile (name, email, phone) | Event, WaitingList, Invitation, NotificationService |
| Accept/decline invitations | Event, WaitingList, Invitation, NotificationService |
| View events & history | Event, WaitingList, Invitation, NotificationService |
| Scan QR to open event | Event, WaitingList, Invitation, NotificationService |

## Organizer
| Responsibilities | Collaborators |
| :--- | :--- |
| Create/update events | Event, WaitingList, LotteryService, NotificationService |
| Set registration window & capacity | Event, WaitingList, LotteryService, NotificationService |
| Run lottery and replacements | Event, WaitingList, LotteryService, NotificationService |
| View entrants/selected/cancelled | Event, WaitingList, LotteryService, NotificationService |
| Send announcements | Event, WaitingList, LotteryService, NotificationService |

## Administrator
| Responsibilities | Collaborators |
| :--- | :--- |
| Remove events/profiles/images | Event, Entrant, Organizer, NotificationService |
| Browse & audit content | Event, Entrant, Organizer, NotificationService |
| Enforce policy | Event, Entrant, Organizer, NotificationService |

## WaitingList
| Responsibilities | Collaborators |
| :--- | :--- |
| Track interested entrants | Event, Entrant, LotteryService |
| Provide entrant count | Event, Entrant, LotteryService |

## LotteryService
| Responsibilities | Collaborators |
| :--- | :--- |
| Randomly select N entrants | WaitingList, Invitation, NotificationService |
| Draw replacements on decline/expire | WaitingList, Invitation, NotificationService |

## Invitation
| Responsibilities | Collaborators |
| :--- | :--- |
| Represent offer (pending/accepted/declined/expired) | Entrant, Event, LotteryService, NotificationService |
| Set response deadline | Entrant, Event, LotteryService, NotificationService |

## NotificationService
| Responsibilities | Collaborators |
| :--- | :--- |
| Notify winners/losers & cohorts | Entrant, Organizer, Administrator |
| Respect opt-out preferences | Entrant, Organizer, Administrator |
