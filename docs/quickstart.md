# Quickstart — aurekai-tekton

Run Aurekai pipeline templates as Tekton Tasks and Pipelines.

## Requirements

- Kubernetes cluster with Tekton Pipelines installed
- `kubectl` and `tkn` CLI
- `akai` image: `ghcr.io/aurekai/aurekai:0.8.0-alpha.4`

## Apply Tasks

```bash
kubectl apply -f pipelines/
```

## Run Pipeline

```bash
tkn pipeline start aurekai-core-pipeline --use-param-defaults
```

## Validate

```bash
bash tests/validate-schemas.sh
bash tests/validate-scripts.sh
```
