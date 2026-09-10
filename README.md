# Car Rental Management System

**CPS2232 Coursework · Java · Object-Oriented Programming**

A console application for account management, vehicle inventory, rentals, returns,
and rental logs. It demonstrates domain modeling and file-backed application
state in a small coursework system.

## Features and Structure

| File | Responsibility |
|---|---|
| `CarRentalManagementSystem.java` | Login, registration, user/admin menus, and event logging |
| `RentalManager.java` | Accounts, inventory, rentals, persistence, and SMTP integration |
| `User.java` | User record |
| `Vehicle.java` | Vehicle record |

Users can inspect vehicles, rent and return them. Admins can add or remove
vehicles and inspect rental logs. The email path is implemented with JavaMail.

## Setup Required Before Running

The supplied snapshot contains Java sources only. It does not include a build
file, dependency JARs, or the local data files expected by the implementation.

1. Install JDK 8 or later.
2. Supply compatible JavaMail dependencies exposing the `javax.mail` namespace
   and their runtime dependencies in a local `lib/` directory. JavaMail is needed
   to compile the source even if you do not intend to send email.
3. Replace the hard-coded absolute Windows data paths in the source with your
   own local paths. Review both the manager and entry-point logging code.
4. Prepare `Accounts.txt`, `Vehicles.txt`, and `Log.txt` at those paths.
5. Review SMTP configuration before using the rental-email path.

Expected input layouts, as parsed by the current implementation:

```text
Accounts.txt: email,password,role,rentalCount
Vehicles.txt: id,brand,model,color,capacity,rentPrice,length,width,isAvailable
```

The account role is `admin` or `user`; availability is stored as a text field.
Use local demonstration data only.

## Compile and Run

After configuring paths and dependencies, run from the project root:

```bash
javac -cp "lib/*" -d out *.java
```

Windows:

```powershell
java -cp "out;lib/*" Project.CarRentalManagementSystem
```

Linux or macOS:

```bash
java -cp "out:lib/*" Project.CarRentalManagementSystem
```

The source package is `Project`. The dependency classpath is required; a bare
`javac *.java` is insufficient without JavaMail installed on the classpath.

## Current Limitations

This is a coursework prototype. Account passwords are stored in plain text,
administrator verification is hard-coded, and persistence relies on local text
files rather than a database. It has not been verified as a clean installation
or a production-ready rental service. No fresh execution test was performed
during the documentation review.
