# Installation
## Step 1: Install NodeJs & NPM using terminal
* sudo apt install nodejs
* sudo apt install npm

## Step 2: Clone Virtual Conference repository using terminal
* git clone git@github.com:DutchJelly/VirtualConference.git

## Step 3: Change to the right directories using two terminals and install all dependencies
### Terminal 1:
* cd VirtualConference/frontend/
* npm install
### Terminal 2:
* cd VirtyalConference/backend/
* npm install

## Step 4: Run application (development)
### Terminal 1:
* npm run dev
### Terminal 2:
* npm run dev

# Change port
There is a file named .env in the backend directory, in this file you can change the API port and the socket port.
