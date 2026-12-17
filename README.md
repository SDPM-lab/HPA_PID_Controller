# Kubernetes HPA Autoscaling Approach based on PID Control Algorithm

This is a Kubernetes HPA auto-scaling algorithm project based on the PID controller design (PIDC-HPA).
The project consists of two main parts: the algorithm execution and the microservice configuration for testing.

> **Status:** research code uploaded in July 2024; the last commit is from 2024-07-20 and the repository is not maintained.

## Folder Structure

```plaintext
├── Algorithm
│   ├── Code
│   │   └── QuickUpSlowDown.py      # The autoscaler loop (PIDC-HPA)
│   ├── impartantdata
│   │   └── gkeauth.json            # Template of a GCP service-account key file
│   ├── src
│   │   ├── Get_Metric_information  # Read cluster / namespace / pod CPU metrics
│   │   ├── Replicaset_Setting      # Read deployment replica counts
│   │   ├── Other                   # Scale or reset deployments, pseudo-code of the algorithm
│   │   └── ExampleHPA.yaml         # The default Kubernetes HPA used for comparison
│   └── README.md
├── Demo-MicroService
│   ├── release
│   │   └── kubernetes-manifests.yaml
│   └── README.md
└── README.md
```

## Algorithm Folder

This folder contains the code for implementing and running PIDC-HPA. See [Algorithm/README.md](Algorithm/README.md) for the original quick start.

- `Code/QuickUpSlowDown.py`: the autoscaler.
- `impartantdata/gkeauth.json`: shows the format of the authentication file the code needs (fill in your own service-account values; don't commit real keys).
- `src`: the individual components of the algorithm, used while developing it.

### How the autoscaler works

`QuickUpSlowDown.py` runs in an endless loop. Every 35 seconds it:

1. Lists the deployments in the `onlineshop` namespace and their replica counts.
2. Reads pod CPU usage from the Metrics API (`metrics.k8s.io/v1beta1`) and averages it over the ready replicas.
3. Compares the value with the target (`RatioTarget = 70`) using a tolerance of `Threshold = 0.10`:
   - **Quick up** when `ratio > 1.1`: `replicas = ceil(ratio × replicas) + 2`
   - **Slow down** when `ratio < 0.9`: `replicas = ceil(1/3 × replicas + 2/3 × replicas × ratio)`
   - Otherwise the replica count is kept.
4. Limits the result to `MinReplicaSet = 1` … `MaxReplicaSet = 30` and patches the deployment scale. The `loadgenerator` deployment is skipped.

These constants are at the top of the script; the namespace `onlineshop` is hard-coded.

### Requirements

- Python 3.7+
- A Kubernetes cluster (1.26+) with `kubectl` configured (the script calls `config.load_kube_config()`)
- Metrics Server installed in the cluster (the original README also lists a sidecar and Prometheus)
- Python packages: `kubernetes`; for the GKE helper scripts in `src`, also the Google Cloud client libraries (`google-cloud-container`, `google-auth`, `google-api-core`, `googleapis-common-protos`)

### How to use

1. Deploy the demo microservices (see below).
2. Generate load on the frontend. The original instructions run Locust inside the load generator container and enter the frontend URL and load in the Locust UI.
3. Edit the credentials path (`GOOGLE_APPLICATION_CREDENTIALS`) at the top of `QuickUpSlowDown.py`, then run it:
   ```sh
   python Algorithm/Code/QuickUpSlowDown.py
   ```
   For each scaling step it prints the deployment name, the average utilization and the replica count before and after.

To compare with the built-in HPA, `src/ExampleHPA.yaml` is an `autoscaling/v2` HorizontalPodAutoscaler for `frontend` with a CPU target of 70% (1–3 replicas).

## Demo-MicroService Folder

This folder contains the Kubernetes manifests of the microservice used for testing: Google Cloud's [Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo) (images `v0.9.0`, services such as `frontend`, `cartservice`, `checkoutservice`, `loadgenerator` and `redis-cart`). See [Demo-MicroService/README.md](Demo-MicroService/README.md) for deployment on a local cluster or on GKE. In short:

```sh
kubectl create namespace onlineshop
kubectl apply -f ./Demo-MicroService/release/kubernetes-manifests.yaml -n onlineshop
```

- `release`: YAML file for configuration.
