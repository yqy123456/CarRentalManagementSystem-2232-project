# CarRentalManagementSystem-2232-project

This repository contains a Java console-based car rental management system project for the `2232` course.

## Features

- User login and account creation
- Admin and normal user roles
- Vehicle listing and detail viewing
- Vehicle rental and return workflow
- Rental log viewing for admins
- Email confirmation support for rentals

## Project Structure

- `CarRentalManagementSystem.java`: main entry point and menu flow
- `RentalManager.java`: account, vehicle, rental, log, and email logic
- `User.java`: user model
- `Vehicle.java`: vehicle model

## Requirements

- JDK 8 or later
- JavaMail dependency if you want email sending to work
- Local data files used by the current code:
  - `Accounts.txt`
  - `Vehicles.txt`
  - `Log.txt`

## Compile and Run

Compile:

```bash
javac -d . *.java
```

Run:

```bash
java Project.CarRentalManagementSystem
```

## Notes

- The source files use the package name `Project`.
- The current implementation reads and writes several files using absolute Windows paths.
- Email sending is configured in the source code through SMTP settings.
