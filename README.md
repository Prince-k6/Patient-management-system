# Patient Management System API

A REST API built with FastAPI for managing patient records. Data is stored locally in `patients.json`, and the API automatically calculates each patient's BMI and health verdict.

## Features

- Create, view, update, and delete patient records
- Calculate BMI from height and weight
- Categorize patients by BMI verdict
- Sort patients by height, weight, or BMI
- Interactive API documentation with Swagger UI

## Tech Stack

- Python
- FastAPI
- Pydantic
- Uvicorn
- JSON file storage

## Project Structure

```text
.
├── main.py          # FastAPI application and API routes
├── patients.json    # Local patient database
├── requirements.txt # Python dependencies
├── notes.ipynb      # Development notes
└── myenv/           # Python virtual environment
```

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/Prince-k6/Patient-management-system.git
cd Patient-management-system
```

### 2. Create and activate a virtual environment

```bash
python3 -m venv myenv
source myenv/bin/activate
```

On Windows:

```bash
myenv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the server

```bash
uvicorn main:app --reload
```

The API will be available at `http://127.0.0.1:8000`.

## API Documentation

- Swagger UI: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
- ReDoc: [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | API welcome message |
| `GET` | `/about` | API description |
| `GET` | `/view` | Return all patients |
| `GET` | `/patient/{patient_id}` | Return one patient |
| `GET` | `/sort?sort_by=height&order=asc` | Sort patients by height, weight, or BMI |
| `POST` | `/create` | Create a patient |
| `PUT` | `/edit/{patient_id}` | Update a patient |
| `DELETE` | `/delete/{patient_id}` | Delete a patient |

### Create Patient

```http
POST /create
Content-Type: application/json
```

```json
{
  "id": "P006",
  "name": "Test Patient",
  "city": "Delhi",
  "age": 30,
  "gender": "male",
  "height": 1.75,
  "weight": 70
}
```

**Patient field constraints:**

- `id`: Unique patient identifier
- `name`: Patient name
- `city`: Patient city
- `age`: Greater than 0 and less than 120
- `gender`: `male`, `female`, or `others`
- `height`: Height in metres, greater than 0
- `weight`: Weight in kilograms, greater than 0

### Update Patient

All update fields are optional. Only include fields that need to be changed.

```http
PUT /edit/P006
Content-Type: application/json
```

```json
{
  "city": "Mumbai",
  "weight": 72
}
```

When a patient is updated, the API recalculates BMI and the verdict before saving.

### Sort Patients

```http
GET /sort?sort_by=bmi&order=desc
```

- Supported `sort_by` values: `height`, `weight`, `bmi`
- Supported `order` values: `asc`, `desc`
- Default order: `asc`

## BMI Calculation

BMI is calculated using metres and kilograms:

```text
BMI = weight / (height * height)
```

The calculated BMI is rounded to two decimal places. The API also stores a verdict generated from the BMI.

## Data Storage

Patient records are saved in `patients.json`. The JSON object uses patient IDs as keys and stores patient details without the `id` field inside each value.

Example:

```json
{
  "P001": {
    "name": "Ananya Verma",
    "city": "Guwahati",
    "age": 28,
    "gender": "female",
    "height": 1.65,
    "weight": 90,
    "bmi": 33.06,
    "verdict": "Obese"
  }
}
```
