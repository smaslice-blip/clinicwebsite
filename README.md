name: Deploy to Firebase Hosting on Push
# This workflow runs whenever code is pushed to the 'main' branch.

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
    types: [opened, synchronize, reopened]

jobs:
  build_and_deploy:
    # Use the latest Ubuntu runner for execution
    runs-on: ubuntu-latest
    
    # Environment variables for Firebase
    env:
      # This variable tells the Firebase CLI what to use as the project ID 
      # from your Firebase account.
      FIREBASE_PROJECT_ID: your-firebase-project-id 

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4
      
      - name: Setup Node.js (required for Firebase CLI)
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install Firebase CLI
        # The Firebase CLI is required to interact with Firebase services
        run: npm install -g firebase-tools
      
      # Since your project is a single index.html file, we don't need a 
      # separate build step, but we ensure the Firebase config is in place.
      
      - name: Deploy to Firebase Hosting
        # The 'only' flag ensures we only deploy Hosting assets.
        run: firebase deploy --only hosting
        env:
          # This secret token is automatically generated when you link 
          # GitHub to Firebase during the initial `firebase init` setup.
          FIREBASE_TOKEN: ${{ secrets.FIREBASE_SERVICE_ACCOUNT_YOUR_PROJECT_ID }} 
          # IMPORTANT: Replace YOUR_PROJECT_ID with the actual project ID from the step above.
          # The full secret name will look something like: 
          # FIREBASE_SERVICE_ACCOUNT_CLINIC_WEBSITE_2024

      - name: Notify on Success
        run: echo "Deployment to Firebase Hosting successful!"
