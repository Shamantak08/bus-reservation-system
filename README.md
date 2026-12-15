# Bus Reservation System (C)

A console-based **Bus Reservation System** written in C. It supports user login against a predefined list of accounts, seat booking, ticket cancellation, and bus status lookup over an in-memory set of buses.

## Features

- **User Authentication:** Login with a preset username and password (`loginUser`), with session state tracked via `loggedInUserId`.
- **Ticket Booking:** Search for a bus by number, validate seat availability, and deduct booked seats (`bookTicket`).
- **Ticket Cancellation:** Ensure canceled seats do not exceed currently booked seats (`totalSeats - availableSeats`) and restore availability (`cancelTicket`).
- **Bus Status Lookup:** View bus number, source, destination, total seats, available seats, and fare formatted to two decimal places (`checkBusStatus`).
- **Interactive Menus:** Loop-driven main and user menus using `while (1)`, `if / else`, and `switch`.

## Project Structure

```text
.
├── reservation.c   # Main C source file (rename to match your filename)
└── README.md       # Project documentation
