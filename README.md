
# 🏨 Lanka Grand Hotel – AI Front Desk Agent

![Python](https://img.shields.io/badge/Python-3.12-blue)
![OpenRouter](https://img.shields.io/badge/LLM-OpenRouter-purple)
![SQLite](https://img.shields.io/badge/Database-SQLite-blue)
![Gradio](https://img.shields.io/badge/UI-Gradio-orange)
![Version](https://img.shields.io/badge/Version-2.0-green)

## 📌 Project Overview

Lanka Grand Hotel AI Front Desk Agent is an intelligent
hotel management assistant powered by Large Language
Models and Python.

The system allows customers to interact with a virtual
hotel receptionist through natural language conversations
to check room prices, check availability, manage bookings,
and generate booking invoices.

The application combines LLM tool calling with backend
business logic and an SQLite database.

## ✨ Key Features

- AI-powered hotel front desk assistant
- Natural language conversations
- Room price checking
- Date-based room availability checking
- Room booking management
- Automatic check-out date calculation
- Automatic price calculation
- Backend customer confirmation
- Duplicate booking prevention
- Booking search and retrieval
- Booking cancellation
- Automatic PNG invoice generation
- Session-based pending operations
- Interactive Gradio interface
- Basic multilingual conversation support

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend development |
| OpenRouter | LLM API provider |
| GPT-4.1 Mini | Language model |
| OpenAI SDK | API integration and tool calling |
| SQLite | Database management |
| Gradio | Chatbot user interface |
| Pillow | Invoice image generation |
| Python-dotenv | Environment variable management |
| Jupyter Notebook | Development environment |
| Git & GitHub | Version control |

## 🧠 System Architecture

```mermaid
flowchart TD
    A[Customer] --> B[Gradio Chat Interface]
    B --> C[Python AI Agent]
    C <--> D[OpenRouter LLM]
    C --> E[Tool Call Handler]
    E --> F[Room Price and Availability]
    E --> G[Pending Booking or Cancellation]
    G --> H[Customer Confirmation]
    H --> I[Booking Management]
    F <--> J[(SQLite Database)]
    I <--> J
    I --> K[Invoice Generator]
    K --> L[PNG Invoice]
    I --> B
```

## 🤖 AI Agent Tools

| Tool | Function |
|---|---|
| get_room_price | Retrieve room prices |
| check_availability | Check available rooms |
| save_booking | Prepare and save room bookings through backend confirmation |
| search_booking | Retrieve existing bookings |
| cancel_booking | Cancel confirmed bookings after confirmation |
| create_invoice | Generate booking invoices |

## 🛏️ Room Types

| Room Type | Price Per Night | Total Rooms |
|---|---:|---:|
| Standard | $50 | 10 |
| Deluxe | $90 | 5 |
| Suite | $150 | 3 |

Room prices and inventory are demonstration data.

## 🔄 Booking Workflow

1. Customer requests a room booking.
2. AI agent collects the required information.
3. System checks room availability.
4. Python prepares a pending booking.
5. Customer reviews and confirms the booking.
6. Backend checks for duplicate bookings.
7. Booking is saved to the SQLite database.
8. Invoice is automatically generated.
9. Booking details are returned to the customer.

## 📂 Project Structure

```text
hotel_frontdesk_agent_v2/
│
├── hotel_frontdesk_agent.ipynb
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
│
├── hotel.db
└── invoices/
```

The database and invoice directory are generated locally
and excluded from version control.

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/hotel_frontdesk_agent_v2.git
cd hotel_frontdesk_agent_v2
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the virtual environment

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Linux or macOS:

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure the API key

Create a `.env` file in the project directory.

```env
OPENROUTER_API_KEY=your_api_key_here
```

An OpenRouter account and a valid API key are required.
Model usage may incur API charges.

### 6. Run the application

1. Open the project using Visual Studio Code.
2. Open `hotel_frontdesk_agent.ipynb`.
3. Select the virtual environment as the Python kernel.
4. Run the notebook cells in order.
5. Open the generated local Gradio URL.

## 💬 Example Conversations

- What are your room prices?
- Are deluxe rooms available for my travel dates?
- I want to book a standard room.
- Find my booking.
- I want to cancel my booking.
- Generate my booking invoice.

## 🧪 Testing

The following features were tested during development:

- Room price retrieval
- Room availability checking
- Customer confirmation
- Booking creation
- Duplicate booking prevention
- Booking rejection
- Booking search
- Booking cancellation
- Automatic invoice generation
- Database record verification
- Room availability restoration after cancellation

## 🔐 Security Features

- Environment-based API key management
- Parameterized SQL queries
- Backend booking confirmation
- Duplicate booking prevention
- Booking ID and phone number verification
- Session-based pending operation management
- Sensitive file exclusion through Git ignore rules

## 📸 Screenshots

### Chatbot Interface

![Dashboard](screenshots/dashboard.png)

### Booking Confirmation

![Booking](screenshots/booking.png)

### Generated Invoice

![Invoice](screenshots/invoice.png)

### Booking Cancellation

![Cancellation](screenshots/cancellation.png)


## 🔮 Future Improvements

- Customer authentication and authorization
- Hotel administration dashboard
- Online payment integration
- PDF invoice generation
- Secure invoice downloads
- Email and SMS notifications
- REST API integration
- Voice-based hotel assistant
- Docker containerization
- CI/CD pipeline integration
- Cloud deployment
- Advanced logging and monitoring
- Automated testing

## ⚠️ Disclaimer

This project is an educational and portfolio prototype
using demonstration hotel data.

It is not a production-ready hotel management system.
Additional authentication, privacy controls, input
validation, secure invoice access, and security testing
are required before real-world deployment.

## 👨‍💻 Developer

**Ramesh Dilshan Dissanayaka**


LinkedIn:
https://www.linkedin.com/in/ramesh-dilshan-/

---

Built with Python, OpenRouter, SQLite and Gradio.
