# Helm Chart Setup Guide

This guide walks you through creating a minimal Helm chart with Deployment, Service, and HPA templates.

---

## 🧭 1. Create the Chart

helm create mychart <br>
cd mychart

## 🧹 2. Clean Up Defaults

rm -rf templates/tests<br>
rm -f templates/_helpers.tpl<br>
rm -f templates/*.yaml<br>
rm -f templates/NOTES.txt

## 📂 3. Create Your Three Template Files

touch templates/deployment.yaml<br>
touch templates/service.yaml<br>
touch templates/hpa.yaml

# Final Step
## ✅ Validate the Chart
helm lint .

## ✅ Render the Manifests
helm template .



