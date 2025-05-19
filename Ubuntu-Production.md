# Backend

- Have a postgres database running
- Have a local file server (blob) running as a service by using nginx
- Navigate to `/backend`
- Copy `.env.example` to `.env.production` and fill in the values
- Run the following copmmands:
```
sudo apt install python3-venv python3-full      # Install venv
python3 -m venv .venv                           # Make a venv folder
source .venv/bin/activate                       # Go into the venv                
pip install -r requirements.txt                 # Install requirements
python pokemon_data_generation.py               # Generate pokemon data in json
python graph_data_generation.py                 # Generate graph and store as .json and .pkl
python setup.py                                 # Requires a working connection string to the postgres database
uvicorn main:app --port <port> --env-file .env.production # Start the webserver
```
- Copy the pickled graph data to the file server directory (for example `/srv/pokelink-backend-blob`)

# Frontend

- Navigate to `/frontend`
- Copy `.env.example` to `.env.production` and fill in the values
- Run the following copmmands:
```
npm i                                           # Install dependencies
npm run build                                   # Build the production files
PORT=<port> node build                          # Host the production files
```
