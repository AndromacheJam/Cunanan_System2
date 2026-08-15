# Cunanan_System2 — Employee Microservice (API Provider)

A small JSON REST microservice that provides employee/staff data. Runs on
**port 81** inside the multi-container Docker environment defined in
[`Cunanan_DockerCodebase`](https://github.com/<your-username>/Cunanan_DockerCodebase).
Its sole job is to feed the "Assigned Staff" dropdown on the Main System
(`Cunanan_System1`)'s Create and Update forms.

## Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api.php` | Returns **all** employees as JSON. Consumed by the Main System's dropdown. |
| GET | `/get_employees.php?id={id}` | Example endpoint — returns a **single** employee's data as JSON. |

### Example response — `/api.php`
```json
{
  "status": "success",
  "count": 5,
  "data": [
    { "id": 1, "full_name": "Maria Santos", "position": "Front Desk Officer", "department": "Guest Services", "email": "maria.santos@hotel.com" }
  ]
}
```

## Files

| File | Purpose |
|---|---|
| `index.php` | Landing page describing the available endpoints |
| `db_config.php` | PDO connection to the `employee_db` MySQL schema |
| `api.php` | Returns all employees as JSON (CORS enabled) |
| `get_employees.php` | Returns one employee by `id` as JSON |

## Requirements

This repository is designed to run **inside** the Docker environment defined
in `Cunanan_DockerCodebase` (nginx + php-fpm + MySQL). It is not intended to
be run standalone without that stack.
