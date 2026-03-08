``` mermaid
classDiagram
    %% ── Notification subsystem ──────────────────────────────────────
    class NotificationChannelStrategy {
        <<Interface>>
        +sendTo(to: User, confirmationLink: String, event: Event) void
        +sendTo(to: User, event: Event) void
    }
    class NotificationService {
        -communicationStrategy: NotificationChannelStrategy
        +setCommunicationChannelStrategy(strat: NotificationChannelStrategy)
        +sendMessage(to: User, notificationType: NotificationType)
    }
    class EmailCommunicationStrategy
    class SMSCommunicationStrategy

    class NotificationFactory {
        <<Interface>>
        +createReservationConfirmation() String
        +createReservationCancellation() String
    }
    class NotificationType {
        <<enumeration>>
        CONFIRM_RESERVATION
        CANCEL_RESERVATION
    }
    class EmailNotificationFactory {
        +create(notificationType: NotificationType) Notification
    }
    class SMSNotificationFactory {
        +create(notificationType: NotificationType) Notification
    }
    class Notification {
        <<Interface>>
        +buildMessage() String
    }
    class CancelReservationContent
    class ConfirmReservationContent

    NotificationChannelStrategy <|.. EmailCommunicationStrategy
    NotificationChannelStrategy <|.. SMSCommunicationStrategy
    NotificationService --> NotificationChannelStrategy
    NotificationFactory <|.. EmailNotificationFactory
    NotificationFactory <|.. SMSNotificationFactory
    Notification <|.. CancelReservationContent
    Notification <|.. ConfirmReservationContent
    NotificationService ..> NotificationType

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