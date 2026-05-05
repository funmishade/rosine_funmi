# rosine_funmi

## Architecture Overview

This repository contains a simple Kubernetes deployment architecture for the `rosine_funmi` application.

The architecture is designed around a single application workload running inside a Kubernetes cluster. Kubernetes manages the application lifecycle, including pod creation, rolling updates, restarts, and scaling.

## Components

- **Application Container**: Runs the `rosine_funmi` application image.
- **Kubernetes Deployment**: Defines the desired state for the application, including replicas, labels, container image, and exposed container port.
- **Pods**: Created and managed automatically by the Deployment.
- **Cluster Networking**: Allows the pod to communicate internally within the Kubernetes cluster.

## Deployment Flow

1. The `deployment.yaml` manifest is applied to the Kubernetes cluster.
2. Kubernetes creates the Deployment resource.
3. The Deployment creates and manages the required application pods.
4. If a pod fails, Kubernetes automatically replaces it.
5. Future application updates can be rolled out by updating the container image in `deployment.yaml`.

## Repository Structure

```text
.
├── README.md
└── deployment.yaml
```

## Manifest

This repository intentionally contains only one Kubernetes manifest file: `deployment.yaml`.
