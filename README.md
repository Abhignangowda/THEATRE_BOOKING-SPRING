# CineBook - Theatre Ticket Booking Management System

A web-based application developed using Spring Boot and MySQL to manage theatre ticket bookings with a BookMyShow-style seat map.

## Features

- Book tickets by picking seats on an interactive hall map (rows A-H, 10 seats per row)
- Booked seats are greyed out and refresh when the movie, date or show time changes
- Choose the movie and ticket price from drop-down lists
- View all bookings with a status of Completed, Today or Upcoming
- Update existing bookings (edit customer, movie, show or seats)
- Cancel bookings with a confirmation, which releases the seats
- Reports by show date, by movie and by customer
- Live dashboard showing total bookings, seats sold and total revenue
- Total amount calculated automatically (seats booked x ticket price)
- Prevent the same seat being booked twice for the same movie, date and time
- Validate booking details on both the browser and the server
- Responsive user interface

## Technologies Used

- Java
- Spring Boot
- Spring MVC (REST API)
- Spring Data JPA and Bean Validation
- MySQL (H2 is used only for automated tests)
- HTML
- CSS
- JavaScript (`fetch` API)
- Bootstrap 5 and Bootstrap Icons
- Maven
- Railway (deployment)

## Booking Details

The system manages the following information:

- Booking ID
- Customer Name
- Movie Name
- Show Date
- Show Time
- Seats Booked and Seat Numbers
- Ticket Price
- Total Amount

Available movies: **Doomsday**, **Inception**, **777 Charlie** and **Thare Zameen Par**.
Ticket price options: **150, 200, 250 and 300** (rupees per seat).

## Validation Rules

- Customer name is required and may contain only letters (A-Z, a-z) and up to 2 spaces, but not at the start.
- Movie must be chosen from the drop-down list.
- Ticket price must be chosen from the drop-down list.
- Show date is required and cannot be in the past.
- Show time must be in `hh:mm AM/PM` format, and a show that has already started today cannot be booked.
- At least 1 and at most 10 seats can be booked in one booking.
- The same seat cannot be booked twice for the same movie, date and show time.
- Total amount is always calculated by the server.

## Database Setup

1. Install MySQL.
2. Create a database named `theatre_db`:

   ```sql
   CREATE DATABASE IF NOT EXISTS theatre_db;
   ```

   (The `TheatreBookings` table is created automatically by Hibernate. `TheatreBookingSystem/TheatreBookingSystem/database/schema.sql` is also provided if you prefer to create it manually.)
3. Set these environment variables. Never write real passwords inside the code or push them to GitHub.

   | Variable | Example value | Purpose |
   |---|---|---|
   | `DB_URL` | `jdbc:mysql://localhost:3306/theatre_db` | MySQL connection URL |
   | `DB_USERNAME` | `root` | MySQL username |
   | `DB_PASSWORD` | your MySQL password | MySQL password |
   | `PORT` | `8080` (optional) | Server port |

## How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/Abhignangowda/THEATRE_BOOKING-SPRING.git
   ```

2. Open the project folder `TheatreBookingSystem/TheatreBookingSystem` in Eclipse IDE
   (**File -> Import -> Maven -> Existing Maven Projects**).
3. Configure the MySQL database as described above.
4. Set the `DB_URL`, `DB_USERNAME` and `DB_PASSWORD` environment variables
   (in Eclipse: **Run Configurations -> Environment**).
5. Run `TheatreBookingApplication.java` as a Spring Boot / Java application.
   (From a terminal you can also run `mvn spring-boot:run` inside the project folder.)
6. Open your browser and visit:

   `http://localhost:8080`

To run the automated tests use `mvn test`.

## Project Structure

```
THEATRE_BOOKING-SPRING/
├── README.md
├── .gitignore
├── screenshots/                         # UI screenshots used in this README
└── TheatreBookingSystem/
    └── TheatreBookingSystem/
        ├── pom.xml                      # Maven dependencies and build
        ├── database/
        │   └── schema.sql               # MySQL table script (optional)
        └── src/
            ├── main/
            │   ├── java/com/theatre/
            │   │   ├── TheatreBookingApplication.java   # Application entry point
            │   │   ├── controller/      # REST endpoints
            │   │   ├── service/         # Business rules and validation
            │   │   ├── repository/      # Database access (Spring Data JPA)
            │   │   ├── entity/          # Database table mapping
            │   │   ├── dto/             # Request and response objects
            │   │   ├── mapper/          # Entity <-> DTO conversion
            │   │   ├── exception/       # Custom errors and global handler
            │   │   ├── config/          # App configuration and demo data
            │   │   └── util/            # Show time helper
            │   └── resources/
            │       ├── application.properties           # Settings (uses environment variables)
            │       └── static/                          # Frontend
            │           ├── index.html
            │           ├── css/style.css
            │           └── js/app.js
            └── test/                    # Unit and integration tests
```

## API Endpoints

Base path: `/api/v1/theatre-bookings`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/theatre-bookings` | Get all bookings |
| GET | `/api/v1/theatre-bookings/{id}` | Get booking by ID |
| POST | `/api/v1/theatre-bookings` | Create a new booking |
| PUT | `/api/v1/theatre-bookings/{id}` | Update a booking |
| DELETE | `/api/v1/theatre-bookings/{id}` | Cancel a booking |
| GET | `/api/v1/theatre-bookings/reports/date?showDate=YYYY-MM-DD` | Report by show date |
| GET | `/api/v1/theatre-bookings/reports/movie?movieName=VALUE` | Report by movie |
| GET | `/api/v1/theatre-bookings/reports/customer?customerName=VALUE` | Report by customer |
| GET | `/api/v1/theatre-bookings/reports/summary` | Dashboard totals |
| GET | `/api/v1/theatre-bookings/seats/booked?movieName=&showDate=&showTime=` | Seats already booked for a show |
| GET | `/api/v1/theatre-bookings/hall` | Hall layout and default price |

## Live Demo

Deployed Website:
https://theatrebooking-spring-production.up.railway.app

## Screenshots

### Seat Booking

<img width="1920" height="1080" alt="Seat Booking" src="https://github.com/user-attachments/assets/80584391-1fc4-4582-b08e-c454c1d8dc96" />

### CRUD Operations

<img width="1920" height="1080" alt="CRUD Operations" src="https://github.com/user-attachments/assets/a181cd74-9120-471d-93c4-a688d06226de" />

### Report Details

<img width="1920" height="1080" alt="Report Details" src="https://github.com/user-attachments/assets/1fc34f71-6fbd-450b-837c-eb5f23a4b2bf" />

### Delete cation
<img width="1456" height="786" alt="Screenshot 2026-12-09 at 9 24 20 AM" src="https://github.com/user-attachments/assets/b424eb89-66a9-4319-b87d-ed8eccbf0c6a" />

### Seat editing
<img width="525" height="618" alt="Screenshot 2026-12-09 at 9 23 22 AM" src="https://github.com/user-attachments/assets/cb88713f-e4c2-46dc-9fd5-80187739b18f" />

### movies list
<img width="526" height="607" alt="Screenshot 2026-12-09 at 9 23 10 AM" src="https://github.com/user-attachments/assets/161302bc-6b77-4ece-b469-7e56b06f8af6" />

### validatoins
<img width="515" height="709" alt="Screenshot 2026-12-09 at 9 34 14 AM" src="https://github.com/user-attachments/assets/62f77e08-7a26-46ea-ba4d-beb72b2d7237" />




## Author

**Abhignan**

USN: **4AL24CS003**
