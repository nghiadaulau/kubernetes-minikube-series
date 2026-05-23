# Kubernetes Với Minikube — Hands-on Manifests

Manifest YAML đi kèm series blog **"Kubernetes Với Minikube"** trên
[kkloudtarus.net](https://kkloudtarus.net) — học Kubernetes nền tảng bằng minikube,
bám tài liệu chính thức [kubernetes.io](https://kubernetes.io/vi/docs/home/).

Mỗi thư mục ứng với một bài, chứa manifest đã chạy thật trên minikube
(driver Docker, Kubernetes v1.35).

| Thư mục | Bài | Nội dung |
|---|---|---|
| `03-pod/` | Pod | Pod khai báo bằng YAML |
| `04-deployment/` | Deployment | Deployment + rolling update |
| `05-service/` | Service | ClusterIP, NodePort |
| `06-namespace-labels/` | Namespace/Label | (lệnh trong bài) |
| `07-configmap-secret/` | ConfigMap/Secret | Inject qua env + volume |
| `08-storage/` | Lưu trữ | PVC + pod gắn volume bền |
| `09-ingress/` | Ingress | Định tuyến HTTP theo host |
| `10-probes/` | Probes | liveness + readiness |
| `11-resources-hpa/` | Resources/HPA | requests/limits + autoscale |
| `12-workloads/` | Workloads | Job, CronJob, DaemonSet, StatefulSet |
| `14-capstone/` | Capstone | App nhiều thành phần hoàn chỉnh |

## Chạy thử

```bash
minikube start --driver=docker
kubectl apply -f 04-deployment/deployment.yaml
# ... xong thì:
minikube delete
```
