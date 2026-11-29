# Rest API assignment

Simple CRUD application for managing products:
- **Frontend:** React (Create React App)
- **Backend:** Python, Flask + Flask-RESTful + Peewee (SQLite)

## Project structure

```
task08/
├── python-backend/   # Flask REST API (port 5000)
├── react/            # React frontend (port 3000)
└── postman/          # Postman collection for API testing
```

## Backend

```bash
cd python-backend
python -m venv venv
source venv/bin/activate        # fish: source venv/bin/activate.fish
pip install -r requirements.txt
python db.py -a                 # create products.db with default data
python app.py --port 5000
```

API is available at http://localhost:5000/api/products

### Endpoints

| Method | URL                    | Description          |
|--------|------------------------|----------------------|
| GET    | /api/products          | List all products    |
| POST   | /api/products          | Create a product     |
| GET    | /api/products/{id}     | Get a product by id  |
| PATCH  | /api/products/{id}     | Update a product     |
| DELETE | /api/products/{id}     | Delete a product     |

## Frontend

Create a `.env` file in the `react` directory:

```
REACT_APP_BASE_URL=http://localhost:5000/api
```

Then run:

```bash
cd react
npm install
npm start
```

Open http://localhost:3000. The backend must be running.

## Testing the API

### curl

```bash
curl -i http://localhost:5000/api/products
curl -i -X POST http://localhost:5000/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Eggs","price":12}'
curl -i http://localhost:5000/api/products/1
curl -i -X PATCH http://localhost:5000/api/products/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Sugar (1kg)","price":35}'
curl -i -X DELETE http://localhost:5000/api/products/2
```

### Postman

Import `postman/Products_API.postman_collection.json` into Postman and send the requests.

## Notes

- Python dependencies were updated (Flask 3.x) to work with Python 3.14.
- The product price is stored as an integer in the database.
