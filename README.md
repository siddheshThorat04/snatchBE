Architecture

/snatch-backend
├── src
│   ├── config/
│   │   ├── env.js              # environment variables loader
│   │   ├── db.js               # MongoDB connection
│   │   ├── livekit.js          # LiveKit SDK setup (or Mediasoup instance)
│   │
│   ├── models/
│   │   ├── room.model.js       # Room schema
│   │   ├── user.model.js       # User schema
│   │
│   ├── controllers/
│   │   ├── room.controller.js  # createRoom, getRoom, joinRoom REST APIs
│   │
│   ├── sockets/
│   │   ├── index.js            # main socket setup
│   │   ├── room.socket.js      # join, leave, signaling, snatch events
│   │
│   ├── services/
│   │   ├── room.service.js     # business logic for room/subroom
│   │   ├── livekit.service.js  # creates subrooms, manages tracks
│   │
│   ├── utils/
│   │   ├── logger.js           # Winston logger
│   │   ├── eventSchemas.js     # shared socket event definitions
│   │
│   ├── routes/
│   │   ├── room.routes.js      # Express routes for REST APIs
│   │
│   ├── app.js                  # Express app setup
│   └── server.js               # HTTP + Socket.IO + LiveKit init
│
├── package.json
└── README.md


