# Potaytona

Event management and notification system for live streaming events, specifically designed for the Potaytona charity stream.

## Overview

A Node.js/Express web application for managing giveaway winners and announcements during live streaming events. Features real-time notifications and a simple interface for tracking prizes and winners.

## Features

- **Winner Tracking**: Record giveaway winners with prize details
- **Real-time Notifications**: API endpoint for retrieving recent announcements
- **Message History**: Maintains last 100 messages/winners
- **Simple Web Interface**: Easy-to-use form for adding winners

## Project Structure

```
potaytona/
├── app.js                  # Main Express application
├── package.json            # Node.js dependencies
├── views/                  # EJS templates
├── public/                 # Static assets
├── Stream schedule.txt     # Event schedule
├── announcements.txt       # Event announcements
└── B2B comms.txt          # Business communications
```

## Installation

```bash
npm install
```

## Usage

Start the server:

```bash
node app.js
```

The application will be available at `http://localhost:3000`

## Dependencies

- **express** - Web framework
- **ejs** - Template engine
- **body-parser** - Request body parsing
- **node-fetch** - HTTP client

## API Endpoints

- `GET /` - Main interface
- `POST /submit` - Submit new winner/prize
- `GET /notifications` - Retrieve recent messages (JSON)

## Event Files

- **Stream schedule.txt** - Complete event timeline with interviews and giveaways
- **announcements.txt** - Event announcements and communications
- **B2B comms.txt** - Business-to-business communications

## Author

Laurence Dusoswa

## License

ISC
