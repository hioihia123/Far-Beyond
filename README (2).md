# NYX Insights

Machine learning-based stress and sleep efficiency prediction.

UT Dallas Senior Design | Fall 2026

NYX Insights uses manually entered health measurements or Fitbit data to predict stress and next-night sleep efficiency. It also provides anomaly comparisons, historical trends, and AI-generated explanations.

- Website: https://nyx-insights.fun
- Repository: https://github.com/hioihia123/CS4485_NYX
- Web branch: `feature/final-nyx-integration` (`cef7525`)
- Model branch: `anomaly-detection-final` (`5b11ff8`)

## 1. Project Structure

```text
NyxInsightsWeb/
├── Controllers/       # Authentication, Google Health and prediction APIs
├── Services/          # Google Health, ML and Foundry integration
├── Models/            # Health data and prediction objects
├── Data/              # PostgreSQL database context
├── Migrations/        # Database schema
├── Areas/Identity/    # Login and registration
├── Views/             # Razor frontend
├── wwwroot/           # CSS, JavaScript and images
└── Program.cs         # Application setup

Nyx_New_Model_V16_Latest/   (model branch)
├── daily_clean.csv
├── hourly_clean.csv
├── train_nyx_model_v16.py
├── nyx_v16_features.py
├── score.py
├── test_local_v16.py
├── sample_request.json
├── requirements.txt
└── model_bundle_v16/  # Trained models and metadata
```

The ASP.NET backend connects the frontend to Google Health, the Python prediction API, PostgreSQL and Microsoft Foundry. The web application and prediction API run on separate Azure App Services. GitHub Actions deploys the web application.

## 2. Hardware and Software Requirements

- Windows, macOS or Linux; Git and a modern web browser.
- .NET SDK 8.0.426, ASP.NET Core 8, EF Core 8.0.31 and Npgsql 8.0.11 (NuGet dependencies are in the `.csproj`).
- PostgreSQL (version 16 is suitable for local development).
- Python 3.14, scikit-learn 1.8.0, pandas 3.0.6, NumPy, SciPy, joblib and threadpoolctl.
- Fitbit device and Google Health account for wearable synchronization (optional for manual entry).
- Azure CLI and authorized Microsoft Foundry access for AI explanations.
- Internet access for cloud services. No GPU is required.

## 3. Installation and Setup

### Clone the repository

```bash
git clone -b feature/final-nyx-integration --single-branch https://github.com/hioihia123/CS4485_NYX.git nyx-web
git clone -b anomaly-detection-final --single-branch https://github.com/hioihia123/CS4485_NYX.git nyx-model
```

For the documented revisions, use `git -C nyx-web checkout --detach cef7525` and `git -C nyx-model checkout --detach 5b11ff8`.

### Configure the web application

Create a PostgreSQL development database named `nyx_dev` and a database user, or use an authorized development server. For example, with Docker:

```bash
docker run --name nyx-postgres -e POSTGRES_DB=nyx_dev -e POSTGRES_USER=nyx_dev -e POSTGRES_PASSWORD=CHANGE_ME -p 127.0.0.1:5432:5432 -d postgres:16
```

```bash
cd nyx-web/NyxInsightsWeb
dotnet restore
dotnet dev-certs https --trust
dotnet user-secrets set 'ConnectionStrings:DefaultConnection' 'Host=localhost;Port=5432;Database=nyx_dev;Username=nyx_dev;Password=CHANGE_ME'
dotnet tool install --global dotnet-ef --version 8.0.31
dotnet ef database update -- --environment Development
```

Replace the example password with your own. Skip the tool installation if the correct version is already installed.

### Configure the prediction API

For the hosted service, obtain the current API key from the team:

```bash
dotnet user-secrets set 'NyxPredictor:ScoringUri' 'https://nyx-predictor-v16-anomaly-4485.azurewebsites.net/score'
dotnet user-secrets set 'NyxPredictor:ApiKey' 'YOUR_API_KEY'
```

For local prediction service setup, see Section 5.

### Google Health (optional)

Enable the Google Health API in Google Cloud, create a web OAuth client, add the local callback below as an authorized redirect URI, and add the Google account as a test user if required. Sync the Fitbit device before connecting it to NYX.

```bash
dotnet user-secrets set 'GoogleHealth:ClientId' 'YOUR_CLIENT_ID'
dotnet user-secrets set 'GoogleHealth:ClientSecret' 'YOUR_CLIENT_SECRET'
dotnet user-secrets set 'GoogleHealth:RedirectUri' 'https://localhost:7135/googlehealth/callback'
```

### Microsoft Foundry (optional)

Use an existing Foundry project and agent with the required Azure permissions.

```bash
az login
dotnet user-secrets set 'Foundry:ChatCompletionsUrl' 'YOUR_PROJECT_ENDPOINT'
dotnet user-secrets set 'Foundry:AgentName' 'YOUR_AGENT_NAME'
```

Keep credentials in user secrets, not GitHub. For Azure deployment, use the same configuration keys with `__` in place of `:` and the production Google callback (`https://nyx-insights.fun/googlehealth/callback`).

## 4. How to Run

From `nyx-web/NyxInsightsWeb`:

```bash
dotnet build
dotnet run --launch-profile https
```

Open https://localhost:7135, register and log in.

- **Manual Entry:** Enter the required health measurements and generate a prediction. No Fitbit is needed.
- **Google Health:** Connect your account, sync data, select a valid date and submit a self-reported stress score (1–5). Today's survey is saved for future predictions, not used to predict today's stress.

The dashboard displays predicted stress (1–5), next-night sleep efficiency (0–100%), anomaly comparisons, AI explanations when configured, and saved prediction history.

## 5. Testing and Reproduction

### Model testing

In a new terminal, from the workspace root:

```bash
cd nyx-model/Nyx_New_Model_V16_Latest
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt scikit-learn==1.8.0
python test_local_v16.py
```

Windows users can use the included `setup_python314.bat` and `run_local_test.bat` instead. The test reads `sample_request.json` and should end with `All V16 anomaly-detection checks passed.` It checks predictions, missing history and anomaly results. The sample's personal stress baseline is 2.75 and sleep baseline is 92.8%.

To reproduce training from the included cleaned LifeSnaps data, back up `model_bundle_v16/` first, then run:

```bash
python train_nyx_model_v16.py
python test_local_v16.py
```

Reported participant-grouped five-fold cross-validation results (from `model_bundle_v16/metadata.json`):

| Model | MAE | Baseline MAE | R² |
|---|---:|---:|---:|
| Stress (Gradient Boosting) | 0.8499 | 0.9012 | 0.1013 |
| Sleep (Random Forest) | 2.3104 pp | 3.3783 pp | 0.7388 |

### Local prediction API (optional)

The original deployed FastAPI wrapper is not in the reviewed branches. To run the web app with a local predictor, save the following compatibility wrapper as `local_api.py` in the model directory:

```python
import os, hmac, json
import score
from fastapi import FastAPI, Header, HTTPException

score.init()
app = FastAPI()

@app.post('/score')
def predict(payload: dict, x_nyx_api_key: str = Header(default='')):
    key = os.environ.get('NYX_API_KEY')
    if not key:
        raise HTTPException(503, 'API key not configured')
    if not hmac.compare_digest(x_nyx_api_key, key):
        raise HTTPException(401, 'Invalid API key')
    result = json.loads(score.run(payload))
    if 'error' in result:
        raise HTTPException(500, 'Prediction failed')
    return result
```

With the Python environment activated:

```bash
python -m pip install fastapi uvicorn
export NYX_API_KEY=LOCAL_TEST_KEY
python -m uvicorn local_api:app --host 127.0.0.1 --port 8000
```

From another terminal in the model directory:

```bash
curl -fsS http://127.0.0.1:8000/score -H 'Content-Type: application/json' -H 'X-Nyx-Api-Key: LOCAL_TEST_KEY' --data-binary @sample_request.json
```

Expect HTTP 200 with `predictions` and `anomaly_detection`. Set the web app's `NyxPredictor:ScoringUri` to `http://127.0.0.1:8000/score` and `NyxPredictor:ApiKey` to `LOCAL_TEST_KEY` before running it. On PowerShell, set the environment variable with `$env:NYX_API_KEY = 'LOCAL_TEST_KEY'`.

### Web application testing

| Test | Expected result |
|---|---|
| Register and log in | Dashboard opens |
| Manual prediction | Stress and sleep estimates appear; use daily values from `sample_request.json` (mindfulness: 0/1) |
| Google Health sync | Available Fitbit measurements appear |
| Generate Google Health prediction | Predictions, anomaly comparisons and saved history appear |
| Refresh or sign in again | Saved prediction history is available |
| Sign in as a different user | Previous user's records are not visible |
| Less than 3 days of personal history | Personal comparison unavailable; population comparison still works |
| Foundry configured with authorized identity | AI explanation appears |

## 6. Known Issues and Limitations

- Google Health requires consent, compatible Fitbit data and valid OAuth tokens. Some measurements may be missing.
- Personal anomaly comparisons require at least three valid days in a seven-day window. Anomalies use an absolute z-score of at least 2.
- Stress prediction accuracy is limited. Both models are experimental and not intended for medical diagnosis.
- Foundry explanations may be inaccurate or unavailable without the correct Azure permissions.
- Local and production apps may use different token encryption keys. Use a separate development account and database.
- The cloud services require access and may incur costs. The local API wrapper is a reproduction aid, not the original deployed source. Exact dependency versions and raw-to-clean data preparation are not fully documented.

The reported metrics and test expectations come from the submitted model files. A fresh installation and full retraining have not been independently verified for this guide.
