# Migration Guide: V1 to V2

This guide documents the changes between V1 (components from `kubeflow/kubeflow` repository) and V2 (components from `kubeflow/dashboard` repository), and provides instructions for safely upgrading your Kubeflow Dashboard deployment.

## Background

Up through and including Kubeflow 1.10, the Dashboard components lived in the [`kubeflow/kubeflow`](https://github.com/kubeflow/kubeflow) repository. Starting with V2, these components have been migrated to the [`kubeflow/dashboard`](https://github.com/kubeflow/dashboard) repository.

The first `v2.0.0` release from this repository contains functionally equivalent artifacts to the `v1.10.0` release from `kubeflow/kubeflow`, but with updated naming conventions and container image locations.

For more details about this migration, see [kubeflow/dashboard#118](https://github.com/kubeflow/dashboard/issues/118).

## Prerequisites

- A Kubeflow cluster running version 1.10.0 or above
- `kubectl` configured with access to your cluster
- `kustomize` installed (if rebuilding manifests)

## Summary of Changes

### Container Image Locations

All container images have moved from `ghcr.io/kubeflow/kubeflow/` to `ghcr.io/kubeflow/dashboard/`:

| Component | V1 Image | V2 Image |
|-----------|----------|----------|
| Central Dashboard | `ghcr.io/kubeflow/kubeflow/central-dashboard` | `ghcr.io/kubeflow/dashboard/dashboard` |
| Profile Controller | `ghcr.io/kubeflow/kubeflow/profile-controller` | `ghcr.io/kubeflow/dashboard/profile-controller` |
| Access Management (KFAM) | `ghcr.io/kubeflow/kubeflow/kfam` | `ghcr.io/kubeflow/dashboard/access-management` |
| PodDefaults Webhook | `ghcr.io/kubeflow/kubeflow/poddefaults-webhook` | `ghcr.io/kubeflow/dashboard/poddefaults-webhook` |

### Resource Naming Changes

#### Central Dashboard

The Central Dashboard component has been renamed from `centraldashboard` to `dashboard`:

| Resource Type | V1 Name | V2 Name |
|---------------|---------|---------|
| Deployment | `centraldashboard` | `dashboard` |
| Service | `centraldashboard` | `dashboard` |
| ServiceAccount | `centraldashboard` | `dashboard` |
| ConfigMap (parameters) | `centraldashboard-parameters` | `dashboard-parameters` |
| ConfigMap (config) | `centraldashboard-config` | `dashboard-config` |
| ClusterRole | `centraldashboard` | `dashboard` |
| ClusterRoleBinding | `centraldashboard` | `dashboard` |
| Role | `centraldashboard` | `dashboard` |
| RoleBinding | `centraldashboard` | `dashboard` |

#### PodDefaults Webhook

The PodDefaults Webhook component has been renamed from `admission-webhook-*` to `poddefaults-webhook-*`:

| Resource Type | V1 Name | V2 Name |
|---------------|---------|---------|
| Deployment | `admission-webhook-deployment` | `poddefaults-webhook-deployment` |
| Service | `admission-webhook-service` | `poddefaults-webhook-service` |
| ServiceAccount | `admission-webhook-service-account` | `poddefaults-webhook-service-account` |
| ClusterRole | `admission-webhook-cluster-role` | `poddefaults-webhook-cluster-role` |
| ClusterRoleBinding | `admission-webhook-cluster-role-binding` | `poddefaults-webhook-cluster-role-binding` |
| MutatingWebhookConfiguration | `admission-webhook-mutating-webhook-configuration` | `poddefaults-webhook-mutating-webhook-configuration` |
| Certificate (cert-manager) | `admission-webhook-cert` | `poddefaults-webhook-cert` |

#### Profile Controller & Access Management

The Profile Controller and Access Management (KFAM) components retain the same resource names between V1 and V2. Only the container image locations have changed.

### Label Changes

Labels on the Central Dashboard resources have changed:

| Label | V1 Value | V2 Value |
|-------|----------|----------|
| `app` | `centraldashboard` | `dashboard` |
| `app.kubernetes.io/component` | `centraldashboard` | `dashboard` |
| `app.kubernetes.io/name` | `centraldashboard` | `dashboard` |
| `kustomize.component` | `centraldashboard` | `dashboard` |

### Istio Resources

If you use Istio, the VirtualService and AuthorizationPolicy resources will also need to be updated to reference the new service name (`dashboard` instead of `centraldashboard`).

## Upgrade Instructions

### Option 1: Clean Upgrade (Recommended)

This approach removes all V1 resources before installing V2, ensuring a clean state.

#### Step 1: Remove V1 Components

Delete the existing V1 resources. The resources are identified by their labels:

**Central Dashboard** (label: `app.kubernetes.io/component=centraldashboard`):
```bash
# Namespaced resources
kubectl delete -n kubeflow deployment,service,configmap,serviceaccount,role,rolebinding \
  -l app.kubernetes.io/component=centraldashboard

# Cluster-scoped resources
kubectl delete clusterrole,clusterrolebinding \
  -l app.kubernetes.io/component=centraldashboard

# Istio resources (if applicable)
kubectl delete -n kubeflow virtualservice,authorizationpolicy \
  -l app.kubernetes.io/component=centraldashboard
```

**Profiles Controller** (label: `kustomize.component=profiles`):
```bash
# Namespaced resources
kubectl delete -n kubeflow deployment,service,configmap,serviceaccount,role,rolebinding \
  -l kustomize.component=profiles

# Cluster-scoped resources
kubectl delete clusterrole,clusterrolebinding \
  -l kustomize.component=profiles

# Istio resources (if applicable)
kubectl delete -n kubeflow virtualservice,authorizationpolicy \
  -l kustomize.component=profiles
```

**PodDefaults Webhook** (label: `app.kubernetes.io/component=poddefaults`):
```bash
# Namespaced resources
kubectl delete -n kubeflow deployment,service,configmap,serviceaccount,secret,certificate \
  -l app.kubernetes.io/component=poddefaults

# Cluster-scoped resources
kubectl delete clusterrole,clusterrolebinding,mutatingwebhookconfiguration \
  -l app.kubernetes.io/component=poddefaults
```

**NetworkPolicy** (if using `kubeflow/manifests`):
```bash
kubectl delete networkpolicy -n kubeflow centraldashboard --ignore-not-found
```

> **Important**: Do NOT delete CRDs (CustomResourceDefinitions) or CRs (Custom Resources like PodDefault objects) to preserve user data.

#### Step 2: Install V2 Components

Install the V2 components using the manifests from this repository. Choose the appropriate overlay for your deployment:

**PodDefaults Webhook**:
```bash
# Using cert-manager for certificate management
kustomize build components/poddefaults-webhooks/manifests/overlays/cert-manager | kubectl apply -f -

# Verify the deployment
kubectl wait -n kubeflow --for=condition=Available deployment/poddefaults-webhook-deployment --timeout=5m
```

**Profile Controller**:
```bash
kustomize build components/profile-controller/config/overlays/kubeflow | kubectl apply -f -

# Verify the deployment
kubectl wait -n kubeflow --for=condition=Available deployment/profiles-deployment --timeout=5m
```

**Central Dashboard**:
```bash
# Choose ONE of the following overlays based on your setup:

# If you have KServe/Models Web App:
kustomize build components/centraldashboard/manifests/overlays/kserve | kubectl apply -f -

# If you only use Istio (no KServe):
kustomize build components/centraldashboard/manifests/overlays/istio | kubectl apply -f -

# Verify the deployment
kubectl wait -n kubeflow --for=condition=Available deployment/dashboard --timeout=5m
```

### Option 2: Using kubeflow/manifests

If you deploy Kubeflow using the [kubeflow/manifests](https://github.com/kubeflow/manifests) repository, check for updated references pointing to this repository in newer releases. The manifests repository will be updated to consume V2 components.

## Verification

After upgrading, verify all components are running:

```bash
# Check deployments
kubectl get deployments -n kubeflow | grep -E "dashboard|profiles|poddefaults"

# Check services
kubectl get services -n kubeflow | grep -E "dashboard|profiles-kfam"

# Check pods are running
kubectl get pods -n kubeflow | grep -E "dashboard|profiles|poddefaults"
```

Access the Kubeflow Dashboard through your ingress/gateway to confirm it's working correctly.

## Rollback

If you encounter issues, you can rollback by:

1. Deleting the V2 resources using the same label-based deletion commands (with V2 labels)
2. Re-applying your original V1 manifests from `kubeflow/kubeflow`

## Troubleshooting

### VirtualService/Ingress Issues

If you have custom Istio VirtualServices or Ingress resources that reference `centraldashboard`, update them to reference `dashboard` instead.

### NetworkPolicies

If you have custom NetworkPolicies, update any references from `centraldashboard` to `dashboard`.

### Service Discovery

If other components in your cluster reference the dashboard by service name, update them:
- Old: `centraldashboard.kubeflow.svc.cluster.local`
- New: `dashboard.kubeflow.svc.cluster.local`

## Questions?

If you encounter issues during migration, please:
- Check the [GitHub Issues](https://github.com/kubeflow/dashboard/issues)
- Join the [#kubeflow-platform](https://cloud-native.slack.com/archives/C073W572LA2) Slack channel

