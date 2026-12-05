# Virasha Rental Mobil

A Java-based car rental management system developed as a group project. The application provides a system for managing car rental activities and user accounts.

## Project Structure

```text
VirashaRentalMobil/
│
├── Main.java
├── SQLDatabaseConnection.java
├── Rental_mobil_K7.sql
├── SRS.pdf
├── README.md
│
├── menu/
│   ├── LoginMenu.java
│   ├── SignUpMenu.java
│   │
│   ├── manager/
│   │   ├── ManagerMenu.java
│   │   ├── KelolaCabangMenu.java
│   │   ├── KelolaMobilMenu.java
│   │   ├── KelolaMemberMenu.java
│   │   ├── KelolaPegawaiMenu.java
│   │   └── ProfileManagerMenu.java
│   │
│   ├── member/
│   │   ├── MemberMenu.java
│   │   └── ProfileMenu.java
│   │
│   └── pegawai/
│       ├── PegawaiMenu.java
│       └── ProfilePegawaiMenu.java
│
├── model/
│   ├── AuthResponse.java
│   ├── AuthStatus.java
│   ├── User.java
│   ├── Role.java
│   ├── Member.java
│   ├── Pegawai.java
│   ├── Mobil.java
│   ├── Cabang.java
│   ├── Transaksi.java
│   ├── StatusTransaksi.java
│   ├── Pembayaran.java
│   ├── KondisiMobil.java
│   └── FotoKondisi.java
│
└── service/
    ├── AuthService.java
    ├── UserService.java
    ├── MobilService.java
    └── CabangService.java
```

## Technologies Used

- Java
- Microsoft SQL Server
- JDBC (Java Database Connectivity)
- SQL

## User Roles

The application supports three user roles:

- **Manager** – Manages branches, cars, members, and employees.
- **Member** – Accesses member features and profile management.
- **Pegawai** – Accesses employee features and profile management.

## Setup and Installation

1. Clone or download this repository.
2. Make sure Java JDK is installed.
3. Set up Microsoft SQL Server.
4. Import `Rental_mobil_K7.sql` into your SQL Server database.
5. Configure the database connection in `SQLDatabaseConnection.java`.
6. Run `Main.java` to start the application.

## Project Documentation

- `SRS.pdf` – Software Requirements Specification.
- `Rental_mobil_K7.sql` – Database structure and SQL scripts.

## Contributors

Group 7 – Virasha Rental Mobil