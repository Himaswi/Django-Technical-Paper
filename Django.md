## Django Technical Paper
## 1. Django Settings File

The `settings.py` file is the central configuration file of a Django project.  
It controls how the Django application behaves.

It contains:
- Installed applications
- Database configuration
- Middleware settings
- Static and media files configuration
- Security-related settings
### 1.1 What is SECRET_KEY?

The `SECRET_KEY` is a unique, random string used by Django for cryptographic operations.

It is used for:
- Password hashing
- Session security
- CSRF protection
- Token generation

Important points:
- It must be kept **secret**
- Never commit it to public repositories
- Use environment variables in production

### 1.2 What are the default Django apps inside it? Are there more?

By default, Django includes the following apps:

- `django.contrib.admin` – Admin panel
- `django.contrib.auth` – Authentication system
- `django.contrib.contenttypes` – Content type framework
- `django.contrib.sessions` – Session management
- `django.contrib.messages` – Messaging framework
- `django.contrib.staticfiles` – Static file handling

Yes, there are more optional Django apps such as:
- `django.contrib.sites`
- `django.contrib.humanize`
### 1.3 What is middleware? What are different kinds of middleware?

Middleware is a layer that processes requests and responses globally before they reach views or after views return responses.
Middleware can:
- Modify requests
- Modify responses
- Block requests
- Add security checks
  
**Types of Middleware**

| Middleware | Purpose | What It Protects Against |
|-----------|---------|--------------------------|
| **CSRF Middleware** | Validates CSRF tokens on unsafe requests | Prevents **Cross-Site Request Forgery (CSRF)** attacks |
| **XSS Protection Middleware** | Escapes and filters user input/output | Prevents **Cross-Site Scripting (XSS)** attacks |
| **Clickjacking Protection Middleware** | Adds security headers like `X-Frame-Options` | Prevents **Clickjacking** by blocking iframe embedding |
| **Session Middleware** | Manages session data across requests | Secures user session handling |
| **Authentication Middleware** | Attaches user object to each request | Enables secure user authentication and authorization |

### 1.4 Django Security Overview
Django provides built-in security mechanisms:
- CSRF protection
- XSS protection through auto-escaping
- Clickjacking protection
- Secure password hashing
- SQL injection prevention via ORM

#### 1. CSRF (Cross-Site Request Forgery)
CSRF is an attack where a malicious site performs actions on behalf of an authenticated user.
Django prevents CSRF by:
- Using CSRF tokens
- Validating tokens on POST requests

#### 2. XSS (Cross-Site Scripting)
XSS allows attackers to inject malicious scripts into webpages.
Django prevents XSS by:
- Auto-escaping template variables
- Sanitizing input

#### 3. Clickjacking
Clickjacking tricks users into clicking hidden elements.
Django prevents this using:
- `X-Frame-Options` middleware

### 1.5 What is WSGI?
WSGI (Web Server Gateway Interface) is a standard interface between:
- Web servers (like Nginx, Apache)
- Python web applications (Django)
It allows Django to communicate with web servers in production.

---

## 2. Models File (`models.py`)

The `models.py` file defines database tables using Python classes.

Each model:
- Represents a table
- Each field represents a column
- Each object represents a row

### 2.1 What is ondelete Cascade?
`on_delete=CASCADE` means:
- If the parent record is deleted
- All related child records are automatically deleted
Used in ForeignKey relationships.
### 2.2 Fields and Validators 
**Common Django fields:**

- CharField
- IntegerField
- BooleanField
- DateTimeField
- ForeignKey

**Validators**
Validators ensure data correctness, such as:
- `max_length`
- `min_value`
- `EmailValidator`
### 2.3 Python Module vs Python Class
**Python Module**

- A file containing Python code
- Example: `models.py`

**Python Class**
- A blueprint for creating objects
- Example: Django model class

---
## 3. Django ORM
Django ORM (Object Relational Mapper) allows database operations using Python instead of raw SQL.

Benefits:
- Prevents SQL injection
- Database independent
- Cleaner syntax
### 3.1 Using ORM Queries in Django Shell
Django shell allows testing ORM queries interactively.
Example:
```python
from app.models import User
User.objects.all()
```
### 3.2 Turning ORM into SQL in Django Shell
You can view SQL queries using:
```python
print(User.objects.all().query)
```
This helps understand how ORM translates to SQL.
### 3.3 What are Aggregations?
Aggregations perform calculations on querysets.
| Aggregation Function | Description | Example (Django ORM) |
|----------------------|-------------|----------------------|
| `Count()` | Counts number of records | `User.objects.aggregate(total=Count('id'))` |
| `Sum()` | Calculates total of a field | `Order.objects.aggregate(total_amount=Sum('price'))` |
| `Avg()` | Calculates average value | `Employee.objects.aggregate(avg_salary=Avg('salary'))` |
| `Min()` | Finds minimum value | `Product.objects.aggregate(min_price=Min('price'))` |
| `Max()` | Finds maximum value | `Product.objects.aggregate(max_price=Max('price'))` |

### 3.4 What are Annotations?
In Django, **Annotations** are used to **add calculated fields to each object in a queryset**. These calculated fields are created using database-level operations such as COUNT, SUM, AVG, MIN, or MAX. Annotations are especially useful when you want to include extra information in query results without modifying the database schema.
Annotations work at the **queryset level**, meaning the calculation happens in the database and the result is attached to each row returned.

Annotations allow you to:
- Add **derived data** to each object
- Perform **per-row calculations**
- Avoid multiple database queries
- Improve performance by using SQL aggregation at the database level

Annotations are created using the `annotate()` method in Django ORM.
#### Basic Syntax
```python
from django.db.models import Count
Model.objects.annotate(new_field=Count('related_field'))
```
Here, new_field is a temporary attribute added to each object in the queryset.

#### Difference Between `aggregate()` and `annotate()`
| Method | Returns | Usage |
|------|--------|-------|
| `aggregate()` | Single result (dictionary) | Overall summary |
| `annotate()` | QuerySet with extra field | Per-row calculation |
### 3.5 What is a migration file? Why is it needed?
A migration file in Django is a Python file that contains instructions for changing the database schema.  
It is automatically created when you make changes to models and run the `makemigrations` command.
Example changes include:
- Creating a new table
- Adding or removing a column
- Modifying field types or constraints
Migration files are stored inside the `migrations/` folder of each Django app.
#### Why is a Migration File Needed?
Migration files are needed because:
- Databases do not automatically understand model changes
- They keep the database structure in sync with Django models
- They provide version control for database schema
- They allow safe upgrades and rollbacks
- They ensure consistent database structure across environments (dev, test, prod)

Without migrations, database changes would be manual, error-prone, and inconsistent.

### 3.6 What are SQL Transactions? (Non-ORM Concept)
A SQL transaction is a sequence of one or more SQL operations executed as a **single unit of work**.  
Either all operations succeed or none of them are applied.
Transactions follow **ACID properties**:
- Atomicity
- Consistency
- Isolation
- Durability
### Example 
```sql
BEGIN;

UPDATE accounts SET balance = balance - 500 WHERE id = 1;
UPDATE accounts SET balance = balance + 500 WHERE id = 2;

COMMIT;
```
If any statement fails, the transaction can be rolled back:
```sql
ROLLBACK;
```
####  Why SQL Transactions Are Important
- Prevent partial data updates
- Maintain data integrity
- Protect data during system crashes
- Ensure correctness in financial and critical operations

### 3.7 What are Atomic Transactions?
An atomic transaction ensures that all operations inside a block either complete fully or fail completely.
In Django, atomic transactions are used to wrap multiple database operations safely.
**Atomicity means:**
- All or nothing
  
**Example:**
```python
from django.db import transaction

with transaction.atomic():
    order.save()
    payment.save()
```
If any error occurs inside the block:
- All database changes are rolled back automatically

#### Why Atomic Transactions Are Needed
- Prevent inconsistent database states
- Useful for multi-step operations
- Ensure reliability in concurrent systems
- Simplify error handling








