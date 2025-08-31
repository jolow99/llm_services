# Deployment Guide: vLLM Production Stack for Apertus LLM

This guide walks you through deploying a production-ready vLLM stack for the Apertus LLM model on Amazon EKS.

## Prerequisites

Before starting, ensure you have:
- An EKS auto mode cluster set up and running
- An S3 bucket containing the model weights in the same region as your inference cluster

To familiarize yourself with the stack, read the production stack tutorial at https://docs.vllm.ai/en/latest/deployment/integrations/production-stack.html and take a look at the vllm repository for additional example: https://github.com/vllm-project/production-stack/tree/main/tutorials

## 1. Build Custom vLLM Docker Image

First, create a vLLM docker image using the SwissAI forked version with Apertus model support.

Clone the forked vLLM repository and checkout the Apertus branch:
```bash
git clone -b model/apertus https://github.com/swiss-ai/vllm.git
cd vllm
```

Build the base vLLM docker image (this process takes approximately 4 hours):
```bash
DOCKER_BUILDKIT=1 docker build . \
    --target vllm-openai \
    --tag vllm/vllm-apertus \
    --file docker/Dockerfile \
    --build-arg max_jobs=8 --build-arg nvcc_threads=2 \
    --build-arg RUN_WHEEL_CHECK=false
```

Build the modified image with required transformers version and push to ECR:
```bash
cd ../

docker build -f ./llm_services/docker/Dockerfile.apertus -t vllm-transformers-apertus .

# Authenticate with ECR (replace with your region and account ID)
aws ecr get-login-password --region <your-region> | docker login --username AWS --password-stdin <account-id>.dkr.ecr.<your-region>.amazonaws.com

# Create the repository if it doesn't exist
aws ecr create-repository --repository-name vllm-transformers-apertus --region <your-region>

# Tag and push the image
docker tag vllm-transformers-apertus:latest <account-id>.dkr.ecr.<your-region>.amazonaws.com/vllm-transformers-apertus:latest
docker push <account-id>.dkr.ecr.<your-region>.amazonaws.com/vllm-transformers-apertus:latest
```

## 2. Install Mountpoint S3 CSI Driver

The S3 CSI driver enables loading model weights directly from S3 buckets.

Set up the required components:
- **OIDC Provider**: If you don't have one, follow the [AWS guide](https://docs.aws.amazon.com/eks/latest/userguide/enable-iam-roles-for-service-accounts.html)
- **S3 CSI Driver**: Configure and deploy following the [AWS documentation](https://docs.aws.amazon.com/eks/latest/userguide/s3-csi-create.html)
  - In Step 1, configure permissions for your S3 bucket containing model weights. We recommend that you follow least privileges principle. You should only configure read access to your Amazon S3 bucket.
  - If the IAM role already exists, use this modified command in Step 2:
    ```bash
    eksctl create iamserviceaccount \
        --name s3-csi-driver-sa \
        --namespace kube-system \
        --cluster $CLUSTER_NAME \
        --approve \
        --region $REGION --attach-role-arn $ROLE_ARN
    ```

Patch the daemonset to schedule CSI driver pods on GPU nodes:
```bash
kubectl patch daemonset s3-csi-node -n kube-system -p '                            
{
   "spec": {
    "template": {
      "spec": {
        "tolerations": [
          {
            "key": "CriticalAddonsOnly",
            "operator": "Exists"
          },
          {
            "effect": "NoExecute",
            "operator": "Exists",
            "tolerationSeconds": 300
          },
          {
            "effect": "NoExecute",
            "key": "node.kubernetes.io/not-ready",
            "operator": "Exists"
          },
          {
            "effect": "NoExecute",
            "key": "node.kubernetes.io/unreachable",
            "operator": "Exists"
          },
          {
            "key": "nvidia.com/gpu",
            "operator": "Exists",
            "effect": "NoSchedule"
          }
        ]
      }
    }
  }
}'
```

## 3. Create S3 Persistent Volume Claim

Configure the PVC to mount model weights to worker pods:

1. Adapt the manifest in `./llm_services/kubernetes/s3.yaml` with your bucket name, region and prefix
2. Apply the configuration:
   ```bash
   kubectl apply -f ./llm_services/kubernetes/s3.yaml
   ```

## 4. Create GPU Node Pool

Set up a GPU node pool for your desired instance types:

1. Modify `./llm_services/kubernetes/gpu_nodepool.yaml` to specify:
   - Your desired instance type
   - Capacity block ID (see [Karpenter instructions](https://karpenter.sh/preview/tasks/odcrs/)) - this is only needed once we have the p4/p5 instances for production deployment
2. Apply the node pool configuration:
   ```bash
   kubectl apply -f ./llm_services/kubernetes/gpu_nodepool.yaml
   ```

## 5. Deploy vLLM Production and Observability Stacks

1. Clone and deploy the production stack:
```bash
git clone https://github.com/vllm-project/production-stack.git
````

2. Modify `./llm_services/config/apertus-config.yaml` with your docker registry from Step 1 as well as the desired model name and URL.
3. Deploy the service and the observability stack:

```bash
# Install vLLM stack
helm repo add vllm https://vllm-project.github.io/production-stack
helm install vllm vllm/vllm-stack -f ./llm_services/config/apertus-config.yaml 

# Install observability stack (TODO: migrate to managed Prometheus and Grafana)
# First, fix missing variable in install script
sed -i 's|-f kube-prom-stack.yaml|-f "$SCRIPT_DIR/kube-prom-stack.yaml"|' ./production-stack/observability/install.sh

# Make executable and run
chmod +x ./production-stack/observability/install.sh
./production-stack/observability/install.sh
```


## 6. Configure Load Balancer Access
1. Modify `./llm_services/kubernetes/load_balancer.yaml` with your service name from Step 5.
2. Set up external access to the vLLM service:
```bash
kubectl apply -f ./llm_services/kubernetes/load_balancer.yaml

# Get the endpoint DNS address
kubectl get ingress -n default
```
You can also view the ingress details in the AWS console. 

WARNING: The application load balancer is accessible from the internet. Consider restricting network access through security groups from only your backend (i.e. Zuplo)

## Next Steps

After successful deployment, your vLLM production stack OpenAI-compatible API should be accessible via the load balancer endpoint, and, within the private subnet with its IP address. 

Monitor the deployment using the installed observability stack to ensure optimal performance. The Grafana dashboard can be viewed by forwarding the port to your local machine and opening it in the browser:
```
kubectl --namespace monitoring port-forward svc/kube-prom-stack-grafana 3000:80 --address 0.0.0.0
```

## TODOs for launch - discuss in meeting
 - Restrict subnet communication so that, e.g., the inference pods cannot see the databases for improved security
 - Use secrets manager for vLLM API key
 - Use managed Grafana for secure and simple access