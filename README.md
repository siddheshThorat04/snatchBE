# SnatchBE

Backend for Snatch: Real-time Room Management & LiveKit Integration

## Architecture Overview

```mermaid
graph TD
	 Client[Client App]
	 Server[Express Server]
	 Sockets[Socket.IO]
	 LiveKit[LiveKit Service]
	 DB[(MongoDB)]
	 Client -->|HTTP| Server
	 Client -->|WebSocket| Sockets
	 Server -->|API| LiveKit
	 Server --> DB
	 Sockets --> Server
	 Sockets --> DB
```

## Features
- Real-time room creation and management
- LiveKit video/audio integration
- User authentication and management
- Event logging
- RESTful API & WebSocket support

## Folder Structure
```
├── app.js
├── server.js
├── config/
│   ├── db.js
│   └── livekit.js
├── controllers/
│   └── room.controller.js
├── models/
│   ├── room.model.js
│   └── user.model.js
├── routes/
│   └── room.routes.js
├── services/
│   ├── livekit.service.js
│   └── room.service.js
├── sockets/
│   ├── index.js
│   └── room.socket.js
├── utils/
│   ├── eventSchema.js
│   └── logger.js
├── package.json
└── README.md
```

## Setup & Installation
1. Clone the repository:
	```powershell
	git clone https://github.com/siddheshThorat04/snatchBE.git
	cd snatchBE
	```
2. Install dependencies:
	```powershell
	npm install
	```
3. Configure environment variables in `.env` (see `config/` for details).
4. Start the server:
	```powershell
	npm start
	```

## Usage
- Access REST APIs via `/api/room` endpoints
- Connect via WebSocket for real-time updates
- Integrate with LiveKit for media features

## Technologies Used
- Node.js
- Express.js
- Socket.IO
- MongoDB
- LiveKit

## Contributing
Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

## License
MIT
