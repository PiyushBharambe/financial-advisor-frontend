# Financial Advisor Frontend

A React-based web interface for the AI Personal Financial Advisor system.

## Features

- Interactive dashboard for portfolio visualization
- Real-time investment recommendations
- User profile management
- Portfolio tracking and analysis
- Responsive design using Tailwind CSS
- Data visualization with Chart.js

## Prerequisites

- Node.js 16+
- npm or yarn

## Setup

1. Copy `.env.example` to `.env` and configure:

   ```bash
   cp .env.example .env
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm start
   ```

   This runs the app in development mode at [http://localhost:3000](http://localhost:3000).

## Environment Variables

Required environment variables (see `.env.example`):

- `REACT_APP_BACKEND_URL`: Backend API URL
- `REACT_APP_ML_SERVICE_URL`: ML service URL

## Available Scripts

- `npm start`: Run in development mode
- `npm test`: Run tests
- `npm run build`: Build for production
- `npm run lint`: Run ESLint
- `npm run format`: Format code with Prettier

## Project Structure

```plaintext
src/
├── components/       # Reusable React components
├── config/          # Configuration files
├── pages/           # Page components
├── services/        # API service functions
├── store/          # State management
├── styles/         # CSS and style files
├── utils/          # Utility functions
└── App.js          # Main application component
```

## Component Documentation

### Dashboard

The main interface showing portfolio overview, investment recommendations, and market trends.

### Portfolio Analysis

Interactive charts and graphs displaying investment performance and allocation.

### Investment Recommendations

AI-powered suggestions based on user profile and market conditions.

## Contributing

1. Create a feature branch
2. Make your changes
3. Run tests and linting
4. Submit a pull request

## Security Best Practices

- Use environment variables for sensitive configuration
- Implement proper error handling
- Validate all user inputs
- Follow React security best practices
- Use HTTPS for API calls
