# Hybrid Nextcloud

Setup Nextcloud in a self-hosted Kubernetes cluster using AWS S3 as primary storage, meaning:

	•	All user files are stored directly in S3
	•	Kubernetes PVC is only used for app/config/cache data
	•	No local filesystem storage of user data

Note: using an AWS Aurora DSQL Serverless would be attractive, because there would not be compute charges for ACU usage when there is no user activity, but Nextcloud currently doesn't support the IAM-based authentication flow required by Aurora DSQL Serverless.

## Architecture

![Architecture](arch_diagram.png)

## Prerequisites

- A running Kubernetes cluster with:
  - a StorageClass available
  - a Postgres cluster (Cloud Native PG in this example)
  - Redis service (neither auth enabled nor restrictions via NetworkPolicy in this example)
  - Load balancer (Metal LB in this example)
  - an ingress controller (ingress-nginx-controller)
  - cert-manager for TLS certificates
- An AWS account with an S3 bucket and an IAM user for Nextcloud

## AWS S3 Configuration

### 1. Bucket Setup
* **Create Bucket:** Create a new S3 bucket in the AWS region geographically closest to your Kubernetes cluster.
* **Block Public Access:** Ensure **"Block all public access"** is turned **ON**. Security is handled via IAM credentials; the bucket itself should remain private.
* **Versioning:** This guide assumes **S3 Versioning is Disabled** to minimize costs. Nextcloud manages file versions internally. 
    * *Note: For mission-critical environments, you may enable S3 Versioning as a safety net against database corruption, but be aware this will increase storage costs.*

### 2. Cost Optimization (Lifecycle Rules)
To keep S3 costs at a minimum, go to the **Management** tab of your bucket and create a Lifecycle Rule applied to **all objects**:

* **Intelligent-Tiering Transition:** Set objects to transition to **Intelligent-Tiering** after **0 days**. This automatically moves infrequently accessed data to cheaper tiers, potentially dropping costs from **$0.023/GB** to **$0.004/GB**.
    * *Caution: If you store millions of files smaller than 128KB, the per-object monitoring fee may outweigh the savings.*
* **Abort Incomplete Multipart Uploads:** Set this to **7 days**. This automatically deletes "ghost data" from failed large file uploads that would otherwise sit in your bucket and incur charges.

### 3. IAM Security
Create a dedicated IAM user with **Programmatic Access** and attach the following least-privilege policy, as per this [example](custom_access_for_selfhosted_nextcloud.json).

> [!IMPORTANT]
> This policy includes an IP restriction. Only requests coming from your home/cluster IP will be authorized. If your ISP changes your public IP, you must update this policy in the AWS Console.

## Kubernetes tasks (before installing the Helm chart)

- Create a namespace for Nextcloud.
- Add the Nextcloud Helm repository.
- Create a TLS certificate for your Nextcloud hostname (using cert-manager).
- Create a Postgres database and user for Nextcloud.
- Create Kubernetes Secrets for Postgres and for AWS S3 credentials.
- Install the Nextcloud Helm release (using your `values.yaml`).
- Create a LoadBalancer service if your environment requires it (example: `lb.yaml`).
- Create an Ingress resource (or let Helm manage it if enabled in `values.yaml`).

## Add Nextcloud Helm repo

Source: [Official docs](https://github.com/nextcloud/helm)

```bash
helm repo add nextcloud https://nextcloud.github.io/helm/
helm repo update

helm repo ls
# NAME       URL
# nextcloud  https://nextcloud.github.io/helm/
```

## Create Postgres database (example using CNPG)

Connect to your Postgres cluster (adjust command for your Postgres provider):

```bash
kubectl cnpg psql "{{PSQL_CLUSTER_NAME}}"
# psql prompt
CREATE DATABASE nextcloud ENCODING 'UNICODE';
CREATE USER nextcloud WITH PASSWORD '{{PASSWORD}}';
ALTER DATABASE nextcloud OWNER TO nextcloud;
GRANT ALL PRIVILEGES ON DATABASE nextcloud TO nextcloud;
\l  # list databases
```

## Create secret for AWS S3 bucket

```bash
kubectl create secret generic -n "{{NAMESPACE}}" "{{S3_BUCKET_SECRET_NAME}}" \
  --from-literal=ACCESS_KEY_ID='{{ACCESS_KEY_ID}}' \
  --from-literal=SECRET_ACCESS_KEY='{{SECRET_ACCESS_KEY}}' \
  --from-literal=HOST='{{S3_HOST_OR_ENDPOINT}}' \
  --from-literal=BUCKET='{{BUCKET_NAME}}'
```

Set `HOST` to an endpoint only if using an S3-compatible service; for AWS S3 you can leave it blank.

## Create secret for Postgres credentials

```bash
kubectl create secret generic -n "{{NAMESPACE}}" "{{PG_SECRET_NAME}}" \
  --from-literal=LOGIN='nextcloud' \
  --from-literal=PASSWORD='{{PASSWORD}}' \
  --from-literal=HOST='{{CLUSTER_HOST}}' \
  --from-literal=DATABASE_NAME='nextcloud'
```

## Install / upgrade Helm release

Adjust `values.yaml` with your configuration (S3, DB secrets, ingress settings).

Check your Pod CIDR or Service CIDR. If you use ingress-nginx, you might need to add the LoadBalancer IP or the specific node subnet to this list to avoid "Access through untrusted domain" errors.

The first deployment may take 3-5 minutes to become 'Ready' as Nextcloud initializes the database schema in Postgres and verifies the S3 connection. You may need to increase 'initialDelaySeconds' from 120 seconds. 

```bash
helm upgrade --install "{{RELEASE_NAME}}" nextcloud/nextcloud \
  --version 8.0.1 -n "{{NAMESPACE}}" -f values.yaml
```

## Сreate LoadBalancer service and Ingress manually

If you manage service/ingress resources outside Helm, apply your manifests:

```bash
kubectl apply -f lb.yaml
kubectl apply -f ingress.yaml
```

## Notes & placeholders

 - Replace all `{{PLACEHOLDERS}}` with actual values before applying commands.
 - Keep credentials secure; prefer using an external secret manager if available.

## S3 storage considerations

- Pricing factors to monitor:
  - **Storage (GB‑month):** cost for the amount of data stored per month.
  - **Requests:** PUT/GET/POST/LIST and lifecycle transition requests incur per‑request fees.
  - **Data transfer (egress):** outbound bandwidth from S3 to clients or other regions can be significant.
  - **Lifecycle transitions & retrievals:** moving objects to IA/Glacier and retrieving them has costs and potential retrieval delays.
  - **Recurring costs estimate** $3.05 - $2.25 + $0.88 100GB (~10K photos) (storage + 10% of all files egress)

- Cost‑saving recommendations:
  - keep your bucket in the same AWS region as your cluster to avoid cross‑region egress charges.
  - use lifecycle policies or Intelligent‑Tiering for older/infrequently accessed files.
  - avoid many small objects when possible (request costs add up); prefer bundling or larger multipart uploads.
  - monitor usage with AWS Cost Explorer and S3 Storage Class Analysis.

- Key advantages of AWS S3 over self‑hosted cluster storage:
  - **Scales virtually without provisioning** and provides very high durability (multi‑AZ redundancy).
  - **Reduces operational overhead:** AWS handles replication, backups, and hardware maintenance.
  - **Cost effective for large object stores:** you can often avoid provisioning expensive persistent volumes across nodes.
  - **Built‑in lifecycle, versioning, and IAM controls** for retention, archival, and fine‑grained access.
  - **Decouples storage from compute:** simplifies scaling, restores, and node replacement without moving large volumes.



