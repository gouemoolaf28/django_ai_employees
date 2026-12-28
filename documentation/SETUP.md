# Project Setup and Progress

This document describes the implementation currently present in the repository and how to run it locally.

The project is a Django customer portal for **CoolBreeze AC**, with an AI customer support interface under development. Customers can sign in, browse their orders, inspect delivery information and refund history, and open a chat panel on an order's detail page.

## Progress Overview

| Stage | Current status |
| --- | --- |
| Django project setup | Project configuration, MySQL integration, authentication, and URL routing are implemented. |
| Building data models | Product, order, and refund request models, migrations, admin pages, and demo fixtures are implemented. |
| Customer-facing UI | Login, order list, and order detail templates are implemented. |
| Building the chat interface | **Current stage.** The browser interface displays customer messages; backend messaging and AI responses remain to be implemented. |

## 1. Django Project Setup

The Django project is named `dj_ai_employee_main`. The `orders` application contains the business models, customer views, and order routes.

The setup includes:

- Django's built-in authentication, sessions, CSRF middleware, and administration site.
- A shared `templates/` directory for HTML pages.
- A MySQL database named `ai_employee_db`, configured in `dj_ai_employee_main/settings.py`.
- PyMySQL as the database driver, registered through `pymysql.install_as_MySQLdb()` in `dj_ai_employee_main/__init__.py`.
- `python-decouple` to read `SECRET_KEY` and `DEBUG` from environment variables or the root `.env` file.
- Login redirects to `/orders/`, logout redirects to `/login/`, and protected views use `/login/` as the login URL.
- WSGI and ASGI entry points generated with the project.

### Repository structure

```text
dj_ai_employees/
├── documentation/
│   └── SETUP.md
├── dj_ai_employee_main/
│   ├── __init__.py          # PyMySQL initialization
│   ├── settings.py          # Django and database configuration
│   ├── urls.py              # Admin, authentication, and order routes
│   ├── asgi.py
│   └── wsgi.py
├── orders/
│   ├── admin.py             # Model registration and admin list columns
│   ├── models.py            # Product, Order, and RefundRequest
│   ├── views.py             # Customer order views
│   ├── urls.py
│   ├── tests.py             # Placeholder; no application tests yet
│   ├── migrations/
│   └── fixtures/
│       └── demo_data.json
├── templates/
│   ├── login.html
│   ├── orders_list.html
│   └── order_detail.html    # Order details and chat interface
├── .env                     # Local configuration; values omitted here
└── manage.py
```

## 2. Building Data Models

The application uses Django's built-in `User` model for customer accounts.

| Model | Fields and purpose |
| --- | --- |
| `Product` | Name, description, price, category, and stock availability. |
| `Order` | Customer, optional product reference, stored product name, amount, status, carrier, tracking number, delivery address, and creation/update timestamps. |
| `RefundRequest` | Related order, requesting customer, reason, status, and creation timestamp. |

### Relationships and statuses

- A user can have multiple orders and refund requests.
- A product can be referenced by multiple orders. Deleting a product sets the order's product reference to `NULL`; the separate `product_name` field remains available.
- An order can have multiple refund requests. Deleting an order also deletes its related refund requests.
- Order statuses are `pending`, `dispatched`, `delivered`, and `cancelled`.
- Refund statuses are `pending`, `approved`, and `denied`.
- `Order.updated_at` updates automatically. Both models' `created_at` fields must be supplied when records are created.

### Migrations and administration

Three application migrations are present:

1. `0001_initial`: creates the product, order, and refund request models.
2. `0002_alter_refundrequest_status`: corrects the refund status choices to include `denied`.
3. `0003_rename_product_order_product`: renames the order's `Product` field to `product`.

All three models are registered in the Django admin with list columns for their main business fields.

The demo fixture contains **4 users, 10 products, 10 orders, and 5 refund requests**. Its presence does not establish whether it has already been loaded into a particular database.

## 3. Customer-Facing UI

The customer portal uses Django templates, Bootstrap 5.3.0 CSS loaded from a CDN, and custom inline CSS. Amounts are displayed with the Indian rupee symbol (`₹`).

| Route | Behavior |
| --- | --- |
| `/login/` | Built-in Django login view with a custom sign-in template and invalid-credentials message. |
| `/logout/` | Built-in logout view, called through CSRF-protected POST forms. |
| `/orders/` | Lists the signed-in customer's orders, with amount, date, status, optional carrier, and a detail link. Includes an empty state. |
| `/orders/<order_id>/` | Displays order details, available delivery/tracking information, refund history, and the support panel. |
| `/admin/` | Django administration for authorized staff users. |

The order list uses `@login_required` and filters records by `request.user`. The detail view also includes the current user in its order lookup, so an authenticated customer requesting another customer's order receives a 404. The detail view does not yet have an explicit `@login_required` decorator; anonymous access needs to be handled consistently.

No route is currently defined for `/`. Start at `/login/` or `/orders/`.

## 4. Building the Chat Interface — Current Stage

The chat markup, styling, and JavaScript are currently contained in `templates/order_detail.html`.

### Implemented behavior

- A help card offers a **Get Help** button on the order detail page.
- `showChat()` hides the help card and makes the chat panel visible.
- The panel includes a support header, a static welcome message, a scrollable message area, a text input, and a **Send** button.
- Separate styles distinguish customer messages from agent messages.
- `appendMessage(text, type)` creates a message bubble and inserts its content as text.
- `sendMessage()` trims the input, ignores empty messages, appends the customer message, and clears the input.
- Customers can submit messages with the Send button or the Enter key.

### Still to be implemented

Messages currently remain in the page's DOM and disappear on reload. Sending a message does not make a network request. The welcome message is static, and the green status indicator is decorative.

The next work is to add an authenticated chat endpoint, connect the browser to that endpoint, and integrate the support agent with the current customer's order context. AI responses, conversation storage, loading/error states, and chat-driven refund or delivery actions are not implemented yet.

## Local Development Setup

Run the following commands from the project root.

### 1. Prepare the Python environment

The checked-in workspace contains an `env/` virtual environment using Python 3.12.15. Activate it if it is available and usable:

```bash
source env/bin/activate
```

For a fresh environment:

```bash
python3.12 -m venv env
source env/bin/activate
```

No dependency manifest is currently present. The packages observed in the existing environment are Django 6.1.3, PyMySQL 1.2.4, and python-decouple 3.8, with asgiref 3.13.0 and sqlparse 0.6.1 as supporting dependencies. To reproduce these observed versions:

```bash
python -m pip install Django==6.1.3 PyMySQL==1.2.4 python-decouple==3.8 asgiref==3.13.0 sqlparse==0.6.1
```

### 2. Configure local settings and MySQL

Create a root `.env` file if one does not already exist:

```dotenv
SECRET_KEY=replace-with-your-local-django-secret-key
DEBUG=True
```

Start a local MySQL server, create the `ai_employee_db` database, and grant your local database account access to it. Match the database name, user, password, host, and port in `dj_ai_employee_main/settings.py` to your own installation. The current connection uses `localhost:3306`.

Only `SECRET_KEY` and `DEBUG` are currently read through `config()`. Database settings are literal values in `settings.py`; changing `DB_*` values in `.env` alone will not change the connection. The existing `.env` also spells the host key `BD_HOST`, which would need correction if database configuration is moved to environment variables.

### 3. Apply migrations and optionally load demo data

With MySQL available and configured:

```bash
python manage.py migrate
```

For a fresh development database, optionally load the demo records:

```bash
python manage.py loaddata demo_data
```

Create an administrator if needed:

```bash
python manage.py createsuperuser
```

The login template displays demo credentials, and the corresponding username exists in the fixture. The displayed password has not been verified here. To set a known local password for that fixture user:

```bash
python manage.py changepassword rathan
```

### 4. Start and inspect the portal

```bash
python manage.py check
python manage.py runserver
```

Open `http://127.0.0.1:8000/login/`, sign in, select an order, and click **Get Help**. Verify that sending a message adds a customer bubble; automated replies are pending implementation.

## Verification Status

This document was prepared by reviewing the project configuration, models, migrations, views, routes, templates, fixture contents, and installed package metadata.

`python manage.py check` was attempted during documentation work, but the execution environment blocked the local MySQL socket connection with `Operation not permitted`. Database connectivity, applied migrations, fixture loading, and the complete browser flow were therefore not verified. `orders/tests.py` currently contains only the generated placeholder.
