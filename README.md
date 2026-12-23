# Team Availability Tracker

A responsive full-stack dashboard for managing team members' availability. Users can toggle their status, view colour-coded cards and track the total number of available members.

## Project Overview

The application uses Flask APIs and a SQLite database to store availability states. Changes are displayed only after the server confirms the update.

## Features

- Six sample team members
- Interactive availability toggle switches
- Green cards for available members
- Grey cards for unavailable members
- Live available-member count
- Database storage
- Failed-request error handling
- Mobile-responsive dashboard

## Technologies Used

- Python
- Flask
- SQLite
- HTML
- CSS
- JavaScript
- Google Colab

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /members | Retrieve all team members |
| PATCH | /members/<id> | Update member availability |

## Project Structure

```text
Team-Availability-Tracker/
├── Team_Availability_Tracker.ipynb
├── README.md
└── screenshots/
    ├── desktop.png
    └── mobile.png
```

## Setup and Installation

1. Open the notebook in Google Colab.
2. Run the dependency installation cell.
3. Create the SQLite database and sample members.
4. Run the Flask backend and dashboard cells.
5. Launch the dashboard using the Colab iframe.

## How It Works

1. The dashboard retrieves team members from the database.
2. Each member is displayed as a card.
3. Changing a toggle sends a PATCH request.
4. The card and count update after server confirmation.
5. Failed requests retain the previous displayed state.

## Testing Checklist

- [ ] Availability toggles work correctly.
- [ ] Database states remain after refreshing.
- [ ] Available count matches the cards.
- [ ] Failed requests restore the previous toggle state.
- [ ] Dashboard works on mobile screens.

## Screenshots

### Desktop Dashboard
![Desktop Dashboard](screenshots/desktop.png)

### Mobile Dashboard
![Mobile Dashboard](screenshots/mobile.png)

## Database Note

SQLite stores the availability states during the active
Colab runtime. The database may be lost when the runtime
is reset.

## Author

**T. Nandhini**

## Learning Outcomes

- REST API development
- Database integration
- Frontend and backend communication
- Asynchronous JavaScript
- Responsive web design
- Error handling
