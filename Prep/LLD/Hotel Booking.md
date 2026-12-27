
## Hotel Booking System (Airbnb-style) — Low Level Design (Java)

---

### 1. Requirements

**Functional:**

- Guests can search for available properties by location, dates, guests count
- Hosts can list properties with rooms, pricing, amenities
- Guests can book a property for a date range
- Booking can be confirmed, cancelled
- Payments processed on booking confirmation
- Reviews left by guests after stay

**Non-Functional:**

- No double booking for same room/dates
- Extensible payment methods
- Clean separation between search, booking, payment

---

### 2. Core Entities

|Entity|Responsibility|
|---|---|
|`User`|Base — Guest or Host|
|`Guest`|Makes bookings, writes reviews|
|`Host`|Lists and manages properties|
|`Property`|A listing with rooms, location, amenities|
|`Room`|Bookable unit within a property|
|`Booking`|Records a guest-room-date reservation|
|`Payment`|Handles payment for a booking|
|`Review`|Guest's rating + comment post-stay|
|`SearchService`|Finds available properties by criteria|
|`BookingService`|Creates/cancels bookings, prevents double booking|
|`PaymentService`|Processes payments via strategy|

---

### 3. Class Diagram (textual)

```
User (abstract)
  ├── Guest
  │     ├── List<Booking>
  │     └── List<Review>
  └── Host
        └── List<Property>

Property
  ├── Host
  ├── Address
  ├── List<Room>
  ├── List<Amenity>
  └── List<Review>

Room
  ├── Property
  ├── RoomType
  ├── pricePerNight: double
  └── List<Booking>      ← used to check availability

Booking
  ├── Guest
  ├── Room
  ├── checkIn: LocalDate
  ├── checkOut: LocalDate
  ├── BookingStatus
  └── Payment

Payment
  ├── amount: double
  ├── PaymentStatus
  └── PaymentMethod (interface)
        ├── CreditCardPayment
        ├── PayPalPayment
        └── WalletPayment

SearchService    → searches available properties
BookingService   → creates/cancels bookings
PaymentService   → processes payment via strategy
```

---

### 4. Enums

```java
public enum BookingStatus {
    PENDING, CONFIRMED, CANCELLED, COMPLETED
}

public enum PaymentStatus {
    PENDING, SUCCESS, FAILED, REFUNDED
}

public enum RoomType {
    SINGLE, DOUBLE, SUITE, ENTIRE_PLACE
}

public enum Amenity {
    WIFI, PARKING, POOL, GYM, AIR_CONDITIONING, KITCHEN, PET_FRIENDLY
}
```

---

### 5. Core Classes

#### `Address.java`

```java
public class Address {
    private String street;
    private String city;
    private String country;
    private double latitude;
    private double longitude;

    public Address(String street, String city,
                   String country, double latitude, double longitude) {
        this.street    = street;
        this.city      = city;
        this.country   = country;
        this.latitude  = latitude;
        this.longitude = longitude;
    }

    public String getCity()       { return city; }
    public String getCountry()    { return country; }
    public double getLatitude()   { return latitude; }
    public double getLongitude()  { return longitude; }
}
```

---

#### `User.java` (abstract)

```java
import java.util.UUID;

public abstract class User {
    private String id;
    private String name;
    private String email;
    private String phone;

    public User(String name, String email, String phone) {
        this.id    = UUID.randomUUID().toString();
        this.name  = name;
        this.email = email;
        this.phone = phone;
    }

    public String getId()    { return id; }
    public String getName()  { return name; }
    public String getEmail() { return email; }
}
```

---

#### `Guest.java`

```java
import java.util.ArrayList;
import java.util.List;

public class Guest extends User {
    private List<Booking> bookings;
    private List<Review> reviews;

    public Guest(String name, String email, String phone) {
        super(name, email, phone);
        this.bookings = new ArrayList<>();
        this.reviews  = new ArrayList<>();
    }

    public void addBooking(Booking booking) { bookings.add(booking); }
    public void addReview(Review review)    { reviews.add(review); }

    public List<Booking> getBookings() { return bookings; }
    public List<Review> getReviews()   { return reviews; }
}
```

---

#### `Host.java`

```java
import java.util.ArrayList;
import java.util.List;

public class Host extends User {
    private List<Property> properties;

    public Host(String name, String email, String phone) {
        super(name, email, phone);
        this.properties = new ArrayList<>();
    }

    public void addProperty(Property property) { properties.add(property); }
    public List<Property> getProperties()      { return properties; }
}
```

---

#### `Room.java`

```java
import java.util.ArrayList;
import java.util.List;
import java.util.UUID;

public class Room {
    private String id;
    private String name;
    private RoomType type;
    private double pricePerNight;
    private int maxGuests;
    private List<Booking> bookings;   // used to check availability

    public Room(String name, RoomType type,
                double pricePerNight, int maxGuests) {
        this.id             = UUID.randomUUID().toString();
        this.name           = name;
        this.type           = type;
        this.pricePerNight  = pricePerNight;
        this.maxGuests      = maxGuests;
        this.bookings       = new ArrayList<>();
    }

    public boolean isAvailable(LocalDate checkIn, LocalDate checkOut) {
        for (Booking b : bookings) {
            if (b.getStatus() == BookingStatus.CANCELLED) continue;
            // Overlap check: existing booking overlaps if not (checkOut <= b.checkIn || checkIn >= b.checkOut)
            if (checkIn.isBefore(b.getCheckOut()) &&
                checkOut.isAfter(b.getCheckIn())) {
                return false;
            }
        }
        return true;
    }

    public void addBooking(Booking booking) { bookings.add(booking); }

    public String getId()              { return id; }
    public String getName()            { return name; }
    public RoomType getType()          { return type; }
    public double getPricePerNight()   { return pricePerNight; }
    public int getMaxGuests()          { return maxGuests; }
    public List<Booking> getBookings() { return bookings; }
}
```

---

#### `Property.java`

```java
import java.util.ArrayList;
import java.util.List;
import java.util.UUID;

public class Property {
    private String id;
    private String title;
    private String description;
    private Address address;
    private Host host;
    private List<Room> rooms;
    private List<Amenity> amenities;
    private List<Review> reviews;

    public Property(String title, String description,
                    Address address, Host host) {
        this.id          = UUID.randomUUID().toString();
        this.title       = title;
        this.description = description;
        this.address     = address;
        this.host        = host;
        this.rooms       = new ArrayList<>();
        this.amenities   = new ArrayList<>();
        this.reviews     = new ArrayList<>();
    }

    public void addRoom(Room room)       { rooms.add(room); }
    public void addAmenity(Amenity a)    { amenities.add(a); }
    public void addReview(Review review) { reviews.add(review); }

    public double getAverageRating() {
        return reviews.stream()
            .mapToInt(Review::getRating)
            .average()
            .orElse(0.0);
    }

    public String getId()              { return id; }
    public String getTitle()           { return title; }
    public Address getAddress()        { return address; }
    public Host getHost()              { return host; }
    public List<Room> getRooms()       { return rooms; }
    public List<Amenity> getAmenities(){ return amenities; }
    public List<Review> getReviews()   { return reviews; }
}
```

---

#### `Review.java`

```java
import java.time.LocalDateTime;
import java.util.UUID;

public class Review {
    private String id;
    private Guest guest;
    private Property property;
    private int rating;          // 1–5
    private String comment;
    private LocalDateTime createdAt;

    public Review(Guest guest, Property property,
                  int rating, String comment) {
        this.id         = UUID.randomUUID().toString();
        this.guest      = guest;
        this.property   = property;
        this.rating     = rating;
        this.comment    = comment;
        this.createdAt  = LocalDateTime.now();
    }

    public int getRating()    { return rating; }
    public String getComment(){ return comment; }
    public Guest getGuest()   { return guest; }
}
```

---

### 6. Payment — Strategy Pattern

#### `PaymentMethod.java` (interface)

```java
public interface PaymentMethod {
    boolean processPayment(double amount);
    boolean processRefund(double amount);
}
```

#### `CreditCardPayment.java`

```java
public class CreditCardPayment implements PaymentMethod {
    private String cardNumber;

    public CreditCardPayment(String cardNumber) {
        this.cardNumber = cardNumber;
    }

    @Override
    public boolean processPayment(double amount) {
        System.out.println("Charged $" + amount + " to card ending "
            + cardNumber.substring(cardNumber.length() - 4));
        return true;
    }

    @Override
    public boolean processRefund(double amount) {
        System.out.println("Refunded $" + amount + " to card ending "
            + cardNumber.substring(cardNumber.length() - 4));
        return true;
    }
}
```

#### `PayPalPayment.java`

```java
public class PayPalPayment implements PaymentMethod {
    private String email;

    public PayPalPayment(String email) { this.email = email; }

    @Override
    public boolean processPayment(double amount) {
        System.out.println("Charged $" + amount + " via PayPal: " + email);
        return true;
    }

    @Override
    public boolean processRefund(double amount) {
        System.out.println("Refunded $" + amount + " via PayPal: " + email);
        return true;
    }
}
```

---

#### `Payment.java`

```java
import java.util.UUID;

public class Payment {
    private String id;
    private double amount;
    private PaymentStatus status;
    private PaymentMethod method;

    public Payment(double amount, PaymentMethod method) {
        this.id     = UUID.randomUUID().toString();
        this.amount = amount;
        this.method = method;
        this.status = PaymentStatus.PENDING;
    }

    public boolean process() {
        boolean success = method.processPayment(amount);
        status = success ? PaymentStatus.SUCCESS : PaymentStatus.FAILED;
        return success;
    }

    public boolean refund() {
        boolean success = method.processRefund(amount);
        status = success ? PaymentStatus.REFUNDED : PaymentStatus.FAILED;
        return success;
    }

    public PaymentStatus getStatus() { return status; }
    public double getAmount()        { return amount; }
    public String getId()            { return id; }
}
```

---

#### `Booking.java`

```java
import java.time.LocalDate;
import java.time.temporal.ChronoUnit;
import java.util.UUID;

public class Booking {
    private String id;
    private Guest guest;
    private Room room;
    private LocalDate checkIn;
    private LocalDate checkOut;
    private int guestCount;
    private BookingStatus status;
    private Payment payment;

    public Booking(Guest guest, Room room,
                   LocalDate checkIn, LocalDate checkOut, int guestCount) {
        this.id         = UUID.randomUUID().toString();
        this.guest      = guest;
        this.room       = room;
        this.checkIn    = checkIn;
        this.checkOut   = checkOut;
        this.guestCount = guestCount;
        this.status     = BookingStatus.PENDING;
    }

    public double getTotalPrice() {
        long nights = ChronoUnit.DAYS.between(checkIn, checkOut);
        return nights * room.getPricePerNight();
    }

    public void setPayment(Payment payment) { this.payment = payment; }
    public void setStatus(BookingStatus status) { this.status = status; }

    public String getId()            { return id; }
    public Guest getGuest()          { return guest; }
    public Room getRoom()            { return room; }
    public LocalDate getCheckIn()    { return checkIn; }
    public LocalDate getCheckOut()   { return checkOut; }
    public BookingStatus getStatus() { return status; }
    public Payment getPayment()      { return payment; }
}
```

---

### 7. Services

#### `SearchService.java`

```java
import java.time.LocalDate;
import java.util.List;
import java.util.stream.Collectors;

public class SearchService {
    private List<Property> allProperties;

    public SearchService(List<Property> allProperties) {
        this.allProperties = allProperties;
    }

    public List<Property> search(String city,
                                  LocalDate checkIn,
                                  LocalDate checkOut,
                                  int guestCount) {
        return allProperties.stream()
            .filter(p -> p.getAddress().getCity()
                          .equalsIgnoreCase(city))
            .filter(p -> hasAvailableRoom(p, checkIn, checkOut, guestCount))
            .collect(Collectors.toList());
    }

    private boolean hasAvailableRoom(Property property,
                                      LocalDate checkIn,
                                      LocalDate checkOut,
                                      int guestCount) {
        return property.getRooms().stream()
            .anyMatch(r -> r.getMaxGuests() >= guestCount
                        && r.isAvailable(checkIn, checkOut));
    }
}
```

---

#### `BookingService.java`

```java
import java.time.LocalDate;

public class BookingService {

    // synchronized — prevents double booking under concurrent requests
    public synchronized Booking createBooking(Guest guest,
                                               Room room,
                                               LocalDate checkIn,
                                               LocalDate checkOut,
                                               int guestCount) {
        if (!room.isAvailable(checkIn, checkOut))
            throw new IllegalStateException(
                "Room is not available for selected dates.");

        Booking booking = new Booking(guest, room,
                                      checkIn, checkOut, guestCount);
        room.addBooking(booking);
        guest.addBooking(booking);
        return booking;
    }

    public void cancelBooking(Booking booking) {
        if (booking.getStatus() == BookingStatus.CANCELLED)
            throw new IllegalStateException("Booking already cancelled.");

        booking.setStatus(BookingStatus.CANCELLED);

        // Refund if payment was made
        if (booking.getPayment() != null &&
            booking.getPayment().getStatus() == PaymentStatus.SUCCESS) {
            booking.getPayment().refund();
        }
    }
}
```

---

#### `PaymentService.java`

```java
public class PaymentService {

    public Payment processPayment(Booking booking,
                                   PaymentMethod method) {
        Payment payment = new Payment(booking.getTotalPrice(), method);
        boolean success = payment.process();

        if (success) {
            booking.setPayment(payment);
            booking.setStatus(BookingStatus.CONFIRMED);
        } else {
            booking.setStatus(BookingStatus.CANCELLED);
        }

        return payment;
    }
}
```

---

### 8. Main (Driver)

```java
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {

        // --- Setup Host & Property ---
        Host host = new Host("Ravi", "ravi@email.com", "9999999999");

        Property villa = new Property(
            "Beachside Villa", "Beautiful villa near the beach",
            new Address("12 Coast Rd", "Chennai", "India", 13.08, 80.27),
            host
        );
        villa.addAmenity(Amenity.WIFI);
        villa.addAmenity(Amenity.POOL);

        Room deluxe = new Room("Deluxe Suite", RoomType.SUITE, 150.0, 2);
        villa.addRoom(deluxe);
        host.addProperty(villa);

        // --- Setup Search ---
        List<Property> allProperties = new ArrayList<>();
        allProperties.add(villa);
        SearchService searchService = new SearchService(allProperties);

        // --- Guest searches ---
        Guest guest = new Guest("Arjun", "arjun@email.com", "8888888888");
        LocalDate checkIn  = LocalDate.of(2026, 5, 10);
        LocalDate checkOut = LocalDate.of(2026, 5, 15);

        List<Property> results = searchService.search("Chennai",
                                                       checkIn, checkOut, 2);
        System.out.println("Found " + results.size() + " property(s)");

        // --- Book ---
        BookingService bookingService = new BookingService();
        Booking booking = bookingService.createBooking(
            guest, deluxe, checkIn, checkOut, 2);
        System.out.println("Booking created: " + booking.getId()
            + " | Total: $" + booking.getTotalPrice());

        // --- Pay ---
        PaymentService paymentService = new PaymentService();
        PaymentMethod method = new CreditCardPayment("4111111111111234");
        Payment payment = paymentService.processPayment(booking, method);

        System.out.println("Payment: " + payment.getStatus());
        System.out.println("Booking: " + booking.getStatus());

        // --- Review ---
        Review review = new Review(guest, villa, 5, "Absolutely stunning!");
        villa.addReview(review);
        guest.addReview(review);
        System.out.println("Rating: " + villa.getAverageRating());

        // --- Cancel another booking ---
        Booking booking2 = bookingService.createBooking(
            guest, deluxe,
            LocalDate.of(2026, 6, 1),
            LocalDate.of(2026, 6, 3), 2);
        paymentService.processPayment(booking2, new PayPalPayment("arjun@paypal.com"));
        bookingService.cancelBooking(booking2);
        System.out.println("Booking2: " + booking2.getStatus());
    }
}
```

**Output:**

```
Found 1 property(s)
Booking created: <uuid> | Total: $750.0
Charged $750.0 to card ending 1234
Payment: SUCCESS
Booking: CONFIRMED
Rating: 5.0
Charged $300.0 via PayPal: arjun@paypal.com
Refunded $300.0 via PayPal: arjun@paypal.com
Booking2: CANCELLED
```

---

### 9. Design Patterns Used

|Pattern|Where|Why|
|---|---|---|
|**Strategy**|`PaymentMethod`|Swap payment providers without changing `PaymentService`|
|**Template Method**|`User → Guest / Host`|Shared user fields, specialized behavior|
|**Service Layer**|`SearchService`, `BookingService`, `PaymentService`|Separates business logic from domain objects|
|**Repository-ready**|All services take injected data|Easy to swap in-memory list for DB repository|

---

### 10. Extensibility Points

|What|How|
|---|---|
|New payment method|Implement `PaymentMethod` (e.g. `UPIPayment`, `CryptoPayment`)|
|Discount/coupon|Add `PricingStrategy` interface, inject into `BookingService`|
|Notifications|Add `NotificationService` triggered on booking/cancellation|
|Dynamic pricing|Extend `Room.getPricePerNight()` with date-based pricing logic|
|Availability calendar|Replace `List<Booking>` in `Room` with a dedicated `AvailabilityCalendar`|
|Admin role|Extend `User` with an `Admin` subclass|
|Pagination in search|Add `page` and `size` params to `SearchService.search()`|