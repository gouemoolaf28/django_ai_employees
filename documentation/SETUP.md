# Project Setup and Progress

This document describes the implementation currently present in the repository and how to run it locally.

The project is a Django customer portal for **CoolBreeze AC**, with an AI customer support interface under development. Customers can sign in, browse their orders, inspect delivery information and refund history, and open a chat panel on an order's detail page.

## Progress Overview

| Stage | Current status |
| --- | --- |
| Django project setup | Project configuration, MySQL integration, authentication, and URL routing are implemented. |
| Building data models | Product, order, and refund request models, migrations, admin pages, and demo fixtures are implemented. |
| Customer-facing UI | Login, order list, and order detail templates are implemented. |
| Building the chat interface | The browser interface displays customer messages; backend messaging and AI responses remain to be implemented. |
| Support application and agent tools | **Current stage.** Conversation, message, and agent log models, admin registration, an initial migration, and three Python tools are implemented. Connecting them to the chat and an AI agent remains to be done. |

## 1. Django Project Setup

The Django project is named `dj_ai_employee_main`. The `orders` application contains the business models, customer views, and order routes. The `support` application contains the conversation models and agent tools and is registered in `INSTALLED_APPS`.

The setup includes:

- Django's built-in authentication, sessions, CSRF middleware, and administration site.
- A shared `templates/` directory for HTML pages.
- A MySQL database named `ai_employee_db`, configured in `dj_ai_employee_main/settings.py`.
- PyMySQL as the database driver, registered through `pymysql.install_as_MySQLdb()` in `dj_ai_employee_main/__init__.py`.
- `python-decouple` to read `SECRET_KEY`, `DEBUG`, and the `DB_*` connection settings from environment variables or the root `.env` file.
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
├── support/
│   ├── apps.py              # Support application configuration
│   ├── models.py            # Conversation, Message, and AgentLog
│   ├── admin.py             # Registration of the three support models
│   ├── tools.py             # Order, refund history, and delivery lookup tools
│   ├── tracking_data.py     # Static demo delivery data
│   ├── views.py             # Placeholder; no chat endpoint yet
│   ├── tests.py             # Placeholder; no application tests yet
│   └── migrations/
│       └── 0001_initial.py
├── templates/
│   ├── login.html
│   ├── orders_list.html
│   └── order_detail.html    # Order details and chat interface
├── .env                     # Local configuration; values omitted here
├── requirements.txt         # Pinned Python dependencies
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

## 4. Building the Chat Interface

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

The next work is to add an authenticated chat endpoint, connect the browser to that endpoint, and integrate the support agent with the current customer's order context. The storage models now exist in `support`, but the chat does not yet save or retrieve conversations. AI responses, loading/error states, and chat-driven refund or delivery actions are not implemented yet.

## 5. Support Application and Agent Tools — Current Stage

### Conversation storage and agent logs

The `support` application defines three models in `support/models.py`:

| Model | Fields and purpose |
| --- | --- |
| `Conversation` | Links a customer (`user`) and an `order`, with an automatically recorded `created_at` timestamp. |
| `Message` | Belongs to a conversation and stores a `role` (`user` or `agent`), text `content`, and an automatic creation timestamp. |
| `AgentLog` | Belongs to a conversation and stores an `event_type`, text `message`, and an automatic creation timestamp. |

Agent log event types are `support`, `tool_call`, `tool_result`, `manager`, `risk`, and `final`. These choices describe events that can be stored; the corresponding agents and automatic logging are not implemented yet.

Related records can be accessed through `user.conversations`, `order.conversations`, `conversation.messages`, and `conversation.agentlogs`. Deleting a user or an order deletes its related conversations; deleting a conversation also deletes its messages and logs. There is no uniqueness constraint limiting a customer/order pair to one conversation.

All three models are registered in `support/admin.py`. The `support/0001_initial` migration creates their tables and depends on `orders/0003_rename_product_order_product` and the configured user model. Apply it with the project's usual `python manage.py migrate` command; the presence of the migration file does not establish whether it has been applied locally.

### Available Python tools

The functions in `support/tools.py` are ordinary Python functions. They are not yet exposed through an HTTP endpoint or registered with an AI framework.

| Function | Current behavior and return value |
| --- | --- |
| `get_order_details(order_id)` | Looks up an order by ID. Returns `order_id`, `product_name`, `amount` as a string, `status`, `carrier`, `tracking_number`, `delivery_address` (from `Order.delivery`), `ordered_on` formatted as `%d %b %Y`, and `days_since_order` calculated from the current time. Returns `{"error": "Order #<id> not found."}` when the order does not exist. |
| `get_refund_history(user_id)` | Retrieves the user's refund requests, newest first. Returns `total_refund_requests` and a `history` list containing `order_id`, `product`, `reason`, `status`, and `requested_on` formatted as `%d %b %Y`. A user with no matching requests receives a count of zero and an empty list. |
| `check_delivery_status(tracking_number, carrier)` | Looks up a tracking number in the static `DELIVERY_DATA` mapping, copies the matching dictionary, and adds `tracking_number` and `carrier` to the result. Returns `status`, `last_location`, `last_update`, `estimated_delivery`, and `delay_reason` alongside those two fields. Unknown numbers receive the default `Unknown` status and unavailable-tracking information. |

`support/tracking_data.py` contains four demo tracking numbers: `BD99281733`, `DL44729103`, `EK556612309`, and `BD10293847`. Delivery status is simulated; there is no carrier API call. Relative times such as "Tomorrow" and "2 days ago" are fixed strings, not calculated dates.

The delivery lookup uses `.copy()` before adding response fields so that the shared dictionaries in `DELIVERY_DATA` remain unchanged. The fallback is also a dictionary and follows the same response-building path.

### Integration limits in the current implementation

- The tools do not authenticate the caller or check order ownership. The future chat endpoint must derive the customer from the authenticated request and verify access before calling them.
- `support/views.py` is still a placeholder, and no support route is configured. The browser does not call these tools or persist messages yet.
- `support/tests.py` contains only the generated placeholder.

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

Install the versions pinned in `requirements.txt` (Django, PyMySQL, python-decouple, asgiref, and sqlparse):

```bash
python -m pip install -r requirements.txt
```

### 2. Configure local settings and MySQL

Create a root `.env` file if one does not already exist:

```dotenv
SECRET_KEY=replace-with-your-local-django-secret-key
DEBUG=True
DB_NAME=ai_employee_db
DB_USER=your-local-database-user
DB_PASSWORD=your-local-database-password
DB_HOST=localhost
DB_PORT=3306
```

Start a local MySQL server, create the `ai_employee_db` database, and grant your local database account access to it. Match the `DB_*` values to your own installation. `dj_ai_employee_main/settings.py` reads all five database values through `config()` without defaults. Use the exact key `DB_HOST` for the host.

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

This document reflects a review of the project configuration, models, migrations, views, routes, templates, fixture contents, support tools, static tracking data, and dependency manifest.

An earlier documentation pass attempted `python manage.py check`, but the execution environment blocked the local MySQL socket connection with `Operation not permitted`. This documentation update did not rerun Django or execute the support tools. Database connectivity, applied migrations, fixture loading, and the complete browser flow remain unverified. Both `orders/tests.py` and `support/tests.py` currently contain only generated placeholders. The tool limitations above were identified by reading the implementation.
