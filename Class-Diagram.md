``` mermaid
classDiagram
     %% ── Notification subsystem ──────────────────────────────────────
    class NotificationChannelStrategy {
    <<Interface>>
    +sendTo(to: User, notification: Notification, context: NotificationContext) void
  }

  class NotificationService {
    <<Interface>>
    +sendMessage(channel: NotificationChannel, notificationType: NotificationType, to: User, event: Event, confirmationLink: String) void
  }

  class NotificationServiceImpl {
    +sendMessage(channel: NotificationChannel, notificationType: NotificationType, to: User, event: Event, confirmationLink: String) void
  }

  class EmailCommunicationStrategy
  class SmsCommunicationStrategy

  class NotificationFactory {
    <<Interface>>
    +createReservationConfirmation() Notification
    +createReservationCancellation() Notification
  }
  class EmailNotificationFactory
  class SmsNotificationFactory

  class Notification {
    <<Interface>>
    +subject(context: NotificationContext) String
    +body(context: NotificationContext) String
  }
  class ConfirmReservationContent
  class CancelReservationContent

  class NotificationType {
    <<enumeration>>
    CONFIRM_RESERVATION
    CANCEL_RESERVATION
  }
  class NotificationChannel {
    <<enumeration>>
    EMAIL
    SMS
  }

  class NotificationContext {
    +user: User
    +event: Event
    +confirmationLink: String
    +hasConfirmationLink() boolean
  }

  %% Adapter seam
  class EmailSender {
    <<Interface>>
    +sendEmail(from: String, to: String, subject: String, htmlBody: String) String
  }
  class SmsSender {
    <<Interface>>
    +sendSms(to: String, from: String, body: String) String
  }
  class ResendEmailAdapter
  class TwilioSmsAdapter

  NotificationService <|.. NotificationServiceImpl
  NotificationChannelStrategy <|.. EmailCommunicationStrategy
  NotificationChannelStrategy <|.. SmsCommunicationStrategy

  NotificationFactory <|.. EmailNotificationFactory
  NotificationFactory <|.. SmsNotificationFactory

  Notification <|.. ConfirmReservationContent
  Notification <|.. CancelReservationContent

  NotificationServiceImpl --> NotificationChannelStrategy
  NotificationServiceImpl --> NotificationFactory
  NotificationServiceImpl ..> NotificationType
  NotificationServiceImpl ..> NotificationChannel
  NotificationServiceImpl --> NotificationContext

  EmailCommunicationStrategy --> EmailSender
  SmsCommunicationStrategy --> SmsSender
  EmailSender <|.. ResendEmailAdapter
  SmsSender <|.. TwilioSmsAdapter
    %% ── Auth / Permission ───────────────────────────────────────────
    class JWTService
    class AuthService
    class PermissionAspect {
        +checkPermission(requiresPermission: RequiresPermission) void
    }
    class Permission {
        <<enumeration>>
        CREATE_EVENT
        EDIT_EVENT
        CANCEL_EVENT
        RESERVE_TICKET
        CANCEL_TICKET
    }
    class RequiresPermission {
        <<Interface>>
        +value: Permission
    }

    PermissionAspect --> RequiresPermission
    RequiresPermission --> Permission

    %% ── Repositories ────────────────────────────────────────────────
    class UserRepository
    class EventRepository
    class VenueRepository
    class TicketRepository

    %% ── Roles ───────────────────────────────────────────────────────
    class UserRole {
        -roleName: String
        -permissions: Set~Permission~
        +hasPermission(permission: Permission) boolean
    }
    class AdminRole
    class CustomerRole

    UserRole <|-- AdminRole
    UserRole <|-- CustomerRole
    UserRole --> Permission

    %% ── User ────────────────────────────────────────────────────────
    class UserStatus {
        <<enumeration>>
        ACTIVE
        PENDING_VERIFICATION
        SUSPENDED
        DEACTIVATED
    }
    class User {
        -firstName: String
        -lastName: String
        -email: String
        -phone: Phone
        -userStatus: UserStatus
        -paymentInfo: PaymentInfo
        -userRole: UserRole
        +hasPermission(permission: Permission) Permission
    }
    class Admin
    class Customer

    User <|-- Admin
    User <|-- Customer
    User --> UserStatus
    User --> UserRole
    User --> PaymentInfo

    %% ── Services ────────────────────────────────────────────────────
    class UserService {
        +registerUser(dto: RegisterResponse) RegisterResponse
        +registerAdmin(dto: RegisterRequest) RegisterResponse
        +getUserById(id: String) UserResponse
    }
    class EventService {
        +createEvent() EventResponse
        +cancelEvent() EventResponse
        +searchByEventCategory() EventResponse
    }
    class VenueService {
        +addVenue() VenueResponse
    }
    class PaymentService
    class TicketService

    UserService --> UserRepository
    EventService --> EventRepository
    VenueService --> VenueRepository
    TicketService --> TicketRepository

    %% ── Payment ─────────────────────────────────────────────────────
    class PaymentInfo
    class Payment

    PaymentService --> Payment
    Payment --> PaymentInfo

    %% ── Events ──────────────────────────────────────────────────────
    class Event {
        -date: Date
        -time: Time
        -description: String
        -maxTickets: int
        -organizer: Admin
    }
    class TravelEvent {
        -location: Location
    }
    class VenueEvent {
        -venue: Venue
    }
    class Movie {
        -movieName: String
    }
    class Concert {
        -artist: String
    }
    class Sport {
        -sport: String
        -teams: String[2]
    }

    Event <|-- TravelEvent
    Event <|-- VenueEvent
    VenueEvent <|-- Movie
    VenueEvent <|-- Concert
    VenueEvent <|-- Sport

    %% ── Location & Venue ────────────────────────────────────────────
    class Location {
        -country: String
        -city: String
        -coordinates: double[2]
    }
    class Venue {
        -address: String
        -capacity: integer
        -venueName: String
        -location: Location
    }

    TravelEvent --> Location
    VenueEvent --> Venue
    Venue --> Location

    %% ── Ticket ──────────────────────────────────────────────────────
    class TicketStatus {
        <<enumeration>>
        CONFIRMED
        CANCELLED
    }
    class Ticket {
        -price: BigDecimal
        -status: TicketStatus
        -issueDate: Date
        +getConfirmationLink() String
    }

    Ticket --> TicketStatus
    Ticket --> Event
```