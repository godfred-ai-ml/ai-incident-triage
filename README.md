api/
from fastapi import FastAPI
app = FastAPI()
@app.get("/")
def home():
return {"message": "AI Incident Triage API running"}
