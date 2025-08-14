# Manufacturing-Data-MLOps-Pipeline

End-to-end MLOps project for smart manufacturing efficiency prediction.

## Tech Stack
- Python, Flask, scikit-learn
- Docker, Kubernetes (manifests), Jenkins, ArgoCD (GitOps)

## Structure
- `CODE/`: application, src modules, pipeline, manifests
- `DATA/`: sample dataset (excluded by .gitignore by default)

## Quickstart (local)
```
cd CODE
pip install -r requirements.txt
python pipeline/training_pipeline.py   # prepare artifacts
python application.py                  # start Flask app on :5000
```

## Container
```
cd CODE
docker build -t manufacturing-mlops:latest .
docker run -p 5000:5000 manufacturing-mlops:latest
```

## Kubernetes (example)
```
cd CODE/manifests
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

## CI/CD
See `CODE/Jenkinsfile` for a sample multi-stage pipeline pushing image to DockerHub and syncing via ArgoCD.

## Notes
Large artifacts and raw data are ignored from Git to keep the repo lightweight.
