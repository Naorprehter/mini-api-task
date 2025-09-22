# mini-api-task
Task Objective

Simulate a simple task that junior developers typically receive in a real job: build a small API that returns a dynamic JSON list, work in an organized way with GitHub, and meet a deadline.

📋 What You Need to Do

Build an API service that returns a list of products.

Functional Requirements

Endpoint 1 – All Products
GET /products → Returns an array of products.

Endpoint 2 – Products in Stock
GET /products?inStock=true → Returns only the products where the inStock field is true.

Data Model (Required for Each Item)
{
  "id": 1,
  "name": "Example",
  "price": 19.99,
  "inStock": true
}

Notes

The data can be hardcoded in an array or JSON file.

No database is required at this stage.

The code must be clean and readable: meaningful names, short functions, and short comments where necessary.

🛠️ Development Environment (Choose One)
Option A: Node.js (Express)

Prerequisites

Node.js 18+

npm / pnpm / yarn

Installation & Run

git clone <REPO_URL>
cd <REPO_NAME>
npm install
npm run dev   # or: npm start


Recommended Project Structure

.
├─ src/
│  ├─ data/products.js        # Product array
│  ├─ routes/products.js      # Endpoint definitions
│  └─ app.js                  # Server setup
├─ package.json
└─ README.md


Example Scripts in package.json

{
  "scripts": {
    "start": "node src/app.js",
    "dev": "node src/app.js"
  }
}

Option B: Python (FastAPI or Flask)

Prerequisites

Python 3.10+

Recommended: create a virtualenv

Installation & Run (FastAPI + Uvicorn)

git clone <REPO_URL>
cd <REPO_NAME>
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install fastapi uvicorn
uvicorn app:app --reload


Recommended Project Structure (FastAPI)

.
├─ app.py                     # FastAPI entry point
├─ data/
│  └─ products.json           # Data (optional: can be hardcoded in code)
└─ README.md

🔌 Example Usage (Manual Tests)

Get all products

curl -s http://localhost:3000/products   # Node
# OR
curl -s http://127.0.0.1:8000/products   # FastAPI


Get products in stock only

curl -s "http://localhost:3000/products?inStock=true"
# OR
curl -s "http://127.0.0.1:8000/products?inStock=true"


✅ Expect valid JSON output; result count changes based on inStock.

🧪 Basic Tests (Optional but Recommended)

Ensure server returns HTTP 200.

Ensure Content-Type: application/json.

Verify inStock=true correctly filters results.

Ensure no crashes with unexpected inputs (e.g. inStock=abc).

🧭 GitHub Workflow Guidelines

Create a public repository.

Make small, meaningful commits with clear messages (not just “fix”).

Add a README.md with installation/run instructions.

Include a proper .gitignore (Node: node_modules/, Python: .venv/, __pycache__/).

✅ Success Criteria

✅ Project runs locally without errors.
✅ Two endpoints exist as specified.
✅ Clear README with installation/run steps.
✅ Code is on a public & accessible GitHub repository.
✅ (Bonus) Clean and modular code + basic tests.

📦 Submission

Provide a link to the public GitHub repository:
<URL>

Include short run instructions in the README (as above).

Submission deadline: [Fill in – recommended within 72 hours from task assignment]

🧰 Common Pitfalls (Avoid These)

❌ No README / incomplete instructions.
❌ Server runs on a random port without mentioning it in README.
❌ Route names don’t match the requirements (/items instead of /products).
❌ Invalid JSON (missing commas, wrong key names).
❌ Private or inaccessible repository.
