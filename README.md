# Velocità – Luxury Car Rental Web Application (Database Design)

Group project for ITCS223 Introduction to Web Development (Mahidol University, Faculty of ICT).
This repository contains the **database part** of the project, which I was responsible for.
The full application was built by the team; the original group repository is private.

## My role
- Turned the car-rental requirements into the database design
- Designed the Entity Relationship Diagram (ERD)
- Defined entities, attributes, relationships and constraints to keep data consistent
- Worked with the development team so the database matched what the system needed

## Database: `velocita_db` (MySQL 8.x, 6 tables)
| Table | Purpose |
|-------|---------|
| `admin_info` | Administrator personal details (name, role, date of birth, address) |
| `admin_login` | Login credentials, linked to `admin_info` |
| `car` | Vehicle records (brand, model, year, price, specs, status) |
| `image` | Image URLs linked to each car |
| `log` | Administrator login/logout timestamps |
| `modify_log` | Audit trail of INSERT / UPDATE / DELETE operations on cars |

Seed data covers 37 vehicles across 8 luxury brands.

## Files
- `sec3_gr2_database.sql` – schema and seed data

## How to import
mysql -u root -p < sec3_gr2_database.sql

## Tech
MySQL, SQL (database part). The team's application used Node.js, Express, HTML, CSS and JavaScript.
