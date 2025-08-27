# BEAST Dashboard

A real-time income generation platform powered by autonomous AI agents.

## Features

- **Agent Console**: Real-time chat interface with BEAST AI
- **Opportunity Feed**: Live stream of income ideas ranked by risk/reward
- **Payment Engine**: Generates PayPal payment links
- **Admin Panel**: Configure agent behavior
- **Auth & Security**: JWT login/signup with role-based access

## Tech Stack

- **Frontend**: React + TailwindCSS
- **Backend**: Node.js + Express
- **Database**: MongoDB
- **Auth**: JWT-based login system
- **APIs**: OpenAI, PayPal, and custom endpoints for market data
- **Deployment**: Docker + Vercel (frontend) + Railway (backend)

## Project Structure

```
beast-dashboard/
├── backend/
│   ├── routes/         # API routes
│   ├── models/         # Database models
│   ├── middleware/     # Custom middleware
│   ├── utils/          # Utility functions
│   ├── server.js       # Main server file
│   ├── package.json    # Backend dependencies
│   └── Dockerfile      # Backend Docker configuration
├── frontend/
│   ├── pages/          # Main pages
│   ├── components/     # React components
│   ├── App.js          # Main app component
│   ├── package.json    # Frontend dependencies
│   └── Dockerfile      # Frontend Docker configuration
├── config/
│   ├── .env            # Environment variables (template)
│   └── settings.json   # Application settings
├── docker-compose.yml  # Docker orchestration
└── README.md           # This file
```

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- MongoDB
- Docker (optional, for containerized deployment)

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd beast-dashboard
   ```

2. Install backend dependencies:
   ```bash
   cd backend
   npm install
   ```

3. Install frontend dependencies:
   ```bash
   cd ../frontend
   npm install
   ```

4. Set up environment variables:
   - Copy `config/.env` to `config/.env.local` and fill in your API keys
   - Update MongoDB connection string if needed

### Running the Application

#### Development Mode

1. Start the backend server:
   ```bash
   cd backend
   npm run dev
   ```

2. Start the frontend development server:
   ```bash
   cd frontend
   npm start
   ```

#### Docker Mode

1. Build and start all services:
   ```bash
   docker-compose up --build
   ```

### Deployment

- **Frontend**: Deploy to Vercel
- **Backend**: Deploy to Railway
- **Database**: Use MongoDB Atlas

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/profile` - Get user profile

### Agent
- `POST /api/agent/chat` - Chat with the AI agent
- `GET /api/agent/status` - Get agent status
- `POST /api/agent/approve` - Approve an action

### Market Data
- `GET /api/market/crypto/:symbol` - Get cryptocurrency data
- `GET /api/market/stock/:symbol` - Get stock data
- `GET /api/market/all` - Get all market data

### PayPal
- `POST /api/paypal/pay` - Generate PayPal payment link
- `GET /api/paypal/status/:paymentId` - Get payment status
- `POST /api/paypal/webhook` - Process PayPal webhook

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a pull request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact

For support or questions, please open an issue on GitHub.