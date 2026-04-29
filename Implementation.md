# Implementation

## Project Setup Steps
1. Clone the repository: `git clone https://github.com/pareshpurohit/graminguard.git`
2. Navigate to the project directory: `cd graminguard`
3. Install dependencies: `pip install -r requirements.txt`
4. Set up the PostgreSQL database and configure the `.env` variables.
5. Run the FastAPI server: `uvicorn main:app --reload`

## Code Structure
* `/app` - Contains the main FastAPI application.
* `/routers` - API endpoints for patient data and user authentication.
* `/security` - Hybrid encryption and decryption logic.
* `/database` - PostgreSQL connection and ORM models.

## Repository Link
[GraminGuard GitHub Repository](https://github.com/pareshpurohit/graminguard)