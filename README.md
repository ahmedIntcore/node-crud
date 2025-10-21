# Node CRUD

A simple Node.js CRUD application using Express.

## Installation

```bash
npm install
```

## Run

```bash
npm start
```

## API Endpoints

### Health Check
- `GET /health` - Check server health status

### Items CRUD
- `POST /items` - Create item
- `GET /items` - Get all items
- `GET /items/:id` - Get item by ID
- `PUT /items/:id` - Update item
- `DELETE /items/:id` - Delete item

## Features

- Request logging with timestamps
- Health check endpoint for monitoring
- Error handling middleware
- RESTful API design
