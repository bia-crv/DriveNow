# DriveNow

DriveNow is a car rental management system that I built for my Full Stack Development 1 final project (CA3).
It is a Blazor Web App (.NET 10) that uses Bootstrap for the layout and connects to three REST APIs: cars, bookings and locations.

The idea is that staff from a car rental company can log in and manage the cars, create and delete bookings, see the rental offices and check a dashboard with the main numbers of the fleet.

![Dashboard](docs/screenshots/dashboard.png)

## Features

**Login and access control**
Users need to log in before they can see any page. If they try to open a page without logging in, they go back to the login page. I used a custom AuthenticationStateProvider and the session is saved in Protected Session Storage. There are two types of user: Admin and Staff. Only the Admin can delete cars.

**Dashboard**
Shows the total number of cars, how many are available, how many bookings are active today and how many locations there are. It also shows the next bookings and a bar with the fleet availability.

**Cars**
You can see the cars as cards or as a table, search by make, model or registration, and filter by availability and fuel type. You can add and edit cars in a form with validation, and delete them after a confirmation message. A car that has an active or future booking cannot be deleted.

**Bookings**
You can create a booking by choosing the customer, the car, the pickup location and the dates. Cars that are not available for those dates appear as disabled in the list, so the user can see why they can't choose them. The app shows the estimated cost before saving. Overlapping bookings are blocked. When a booking is deleted, the car becomes available again.

**Locations**
This page is read-only, as the brief asks. You can search the rental offices and click on one to see the details, how many active rentals and upcoming pickups it has, and open it on Google Maps.

**Error handling**
Every page has a loading message, a friendly error message and a message for when there is no data. When the API was offline during my tests, the app kept working and showed a warning instead of crashing.

## Screenshots

Login

![Login](docs/screenshots/login.png)

Dashboard

![Dashboard](docs/screenshots/dashboard.png)

Cars (cards and table)

![Cars cards](docs/screenshots/cars-cards.png)
![Cars table](docs/screenshots/cars-table.png)

Car form with validation messages

![Car form](docs/screenshots/car-form-validation.png)

Bookings

![Bookings](docs/screenshots/bookings.png)

Locations

![Locations](docs/screenshots/locations.png)

Warning when the API is offline

![API error](docs/screenshots/api-error.png)

Mobile view

![Mobile](docs/screenshots/mobile.png)

## Technologies

- Blazor Web App (.NET 10, Interactive Server)
- Bootstrap 5 and Bootstrap Icons
- HttpClient with dependency injection
- EditForm, Data Annotations and ValidationMessage
- Git and GitHub
- JetBrains Rider

## How to run the project

You need the .NET 10 SDK installed.

```bash
git clone https://github.com/bia-crv/DriveNow.git
cd DriveNow
dotnet run --project DriveNow
```

After that, open the link that appears in the terminal (for example http://localhost:5243).
You can also open the solution in Rider or Visual Studio and click Run.

Users for testing:

| Username | Password | Role |
|---|---|---|
| admin | admin123 | Admin (can delete cars) |
| staff | staff123 | Staff |

## How the project is organised

```
DriveNow/
├── Components/
│   ├── Layout/    menu, layouts and login display
│   ├── Pages/     Dashboard, Cars, Bookings, Locations and Login
│   └── Shared/    reusable components
├── Models/        Car, Booking, Location and login models
├── Services/      API services, login and shared state
└── wwwroot/       CSS and static files
```

The pages don't call the APIs directly. Each API has its own service (CarService, BookingService and LocationService), and they all use ApiServiceBase, where I put the error handling in one place. AuthService checks the users and does the login and logout.

FleetStateService keeps the cars, bookings and locations that were loaded, so the pages can share the same data. When something changes, for example a new booking, it tells the other pages to update. It also calculates if a car is available by checking if it has an active booking.

The reusable components I created are AppAlert, DashboardCard, SearchBox, ConfirmDeleteModal, CarFormModal, LoadingSpinner, EmptyState and InitialsAvatar.

## Things I found when testing the API

When I tested the real API, some things were different from the brief, so I changed my models to match the API:

- Bookings use `pickupDate` and `returnDate` instead of StartDate and EndDate, and they also have a `locationId`.
- Locations use `branchName`, `city` and `county` instead of Name, Address and Phone.
- All cars come with `available: true`, so the app calculates the availability using the bookings.
- `GET /locations/{id}` returned 404 for locations that exist in the list, so in this case the app uses the data it already has from the list.
- The API is shared with the class, so the data can change while you are using the app.

## What I would improve

- Use a database and ASP.NET Identity instead of hardcoded users
- Add pagination for long lists
- Allow editing a booking
- Export reports to PDF

## Author

Bianca Oliveira
Student number: 80449
GitHub: [bia-crv](https://github.com/bia-crv)