# Deployment Guide for BEAST Dashboard

This guide will walk you through deploying the BEAST Dashboard application to Vercel (frontend) and Railway (backend).

## Prerequisites

1. A GitHub account
2. A Vercel account
3. A Railway account
4. MongoDB database (MongoDB Atlas recommended)
5. API keys for OpenAI and PayPal

## Deploying to Vercel (Frontend)

### Step 1: Prepare Your Code

1. Ensure your project is committed to a GitHub repository:
   ```bash
   cd beast-dashboard
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourusername/beast-dashboard.git
   git push -u origin main
   ```

### Step 2: Connect to Vercel

1. Go to [vercel.com](https://vercel.com) and sign in/up
2. Click "New Project"
3. Import your GitHub repository
4. Configure the project:
   - Framework: Create React App
   - Root directory: `/frontend`
   - Build command: `npm run build`
   - Output directory: `build`
   - Install command: `npm install`

### Step 3: Set Environment Variables

In your Vercel project settings, add these environment variables:
- `REACT_APP_BACKEND_URL`: Your backend URL (from Railway deployment)
- Any other frontend-specific environment variables

### Step 4: Deploy

Click "Deploy" and wait for the build to complete.

## Deploying to Railway (Backend)

### Step 1: Prepare Your Code

Ensure your backend code is in a separate repository or in a subdirectory of your main repository.

### Step 2: Connect to Railway

1. Go to [railway.app](https://railway.app) and sign in/up
2. Click "New Project"
3. Choose "Deploy from GitHub" and select your repository
4. Select the root directory as `/backend`

### Step 3: Set Environment Variables

In your Railway project settings, add these environment variables:
- `MONGODB_URI`: Your MongoDB connection string
- `JWT_SECRET`: Your JWT secret key
- `OPENAI_API_KEY`: Your OpenAI API key
- `PAYPAL_CLIENT_ID`: Your PayPal client ID
- `PAYPAL_CLIENT_SECRET`: Your PayPal client secret
- `PAYPAL_MODE`: Either "sandbox" or "live"

### Step 4: Configure MongoDB

1. Sign up for MongoDB Atlas at [mongodb.com](https://www.mongodb.com/cloud/atlas)
2. Create a new cluster
3. Create a database user
4. Add your Railway app's IP address to the IP whitelist (or allow access from anywhere for testing)
5. Get the connection string and add it as `MONGODB_URI` in Railway

### Step 5: Deploy

Railway will automatically deploy your application. Monitor the build logs for any errors.

## Post-Deployment Configuration

### Update Frontend API URLs

After deploying your backend, update the frontend to point to your new backend URL:

1. In your Vercel environment variables, set:
   - `REACT_APP_BACKEND_URL`: Your Railway backend URL (e.g., `https://your-app.up.railway.app`)

2. Redeploy your frontend application for the changes to take effect.

### Testing the Deployment

1. Visit your frontend URL (provided by Vercel)
2. Try logging in with the test credentials:
   - Admin: admin@beastdashboard.com / admin123
   - User: user@beastdashboard.com / user123
3. Test the agent console and opportunity feed
4. Try generating a PayPal payment link

## Troubleshooting

### Common Issues

1. **CORS Errors**: Ensure your backend has CORS configured properly and that you're using the correct frontend URL.

2. **Environment Variables Not Set**: Check that all required environment variables are set in both Vercel and Railway.

3. **MongoDB Connection Issues**: 
   - Verify your MongoDB URI is correct
   - Check that your IP is whitelisted in MongoDB Atlas
   - Ensure your credentials are correct

4. **API Key Issues**:
   - Verify your OpenAI and PayPal API keys are correct
   - Check that you have sufficient credits/balance

### Monitoring

- Use Vercel's dashboard to monitor frontend performance
- Use Railway's dashboard to monitor backend logs and performance
- Set up alerts for both services as needed

## Updating Your Deployment

To update your deployed application:

1. Push your changes to GitHub
2. Vercel will automatically redeploy the frontend
3. Railway will automatically redeploy the backend

For environment variable changes:
1. Update them in the respective dashboards
2. Redeploy the affected service