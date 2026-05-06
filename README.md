# 🚀 Helm Lab: Triển khai Production Stack
 
> **Repo:** `k8s-helm-easy`  
> **Mục tiêu:** Triển khai Redis + PostgreSQL từ Bitnami, thực hành Upgrade & Rollback
 
---
 
## 📁 Cấu trúc thư mục
 
```
k8s-helm-easy/
├── redis-values.yaml      # Custom values cho Redis
├── pg-values.yaml         # Custom values cho PostgreSQL
├── current-redis.yaml     # Snapshot values Redis (auto-gen bởi helm get values)
├── current-pg.yaml        # Snapshot values PostgreSQL (auto-gen bởi helm get values)
└── README.md              # File này
```
 
---
 
## 🔧 Bước 0 — Thiết lập Helm Repo
 
### 1. Thêm repo Bitnami
 
```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
```
 
> **Ý nghĩa:** Đăng ký repository Bitnami vào Helm local config, tương tự như `apt-add-repository` trong Ubuntu. Sau lệnh này Helm biết nơi tải chart.
 
### 2. Cập nhật danh sách chart
 
```bash
helm repo update
```
 
> **Ý nghĩa:** Tải lại index file từ tất cả các repo đã đăng ký. Cần chạy định kỳ để nhận chart version mới nhất.
 
### 3. Kiểm tra repo đã thêm
 
```bash
helm repo list
```
 
Kết quả mong đợi:
```
NAME    URL
bitnami https://charts.bitnami.com/bitnami
```
 
### 4. Tìm kiếm chart và ghi lại phiên bản
 
```bash
# Tìm Redis
helm search repo redis
 
# Tìm PostgreSQL
helm search repo postgresql
 
# Xem chi tiết một chart cụ thể (bao gồm default values)
helm show values bitnami/redis
helm show values bitnami/postgresql
```
 
> **Ý nghĩa `--versions`:** Liệt kê tất cả phiên bản lịch sử, hữu ích khi cần ghim phiên bản cụ thể trong CI/CD.
 
---
 
## 🚀 Bước 1 — Triển khai Stack với Custom Values
 
### 1a. Cài đặt Redis
 
```bash
helm install my-redis bitnami/redis \
  -f redis-values.yaml \
  --set auth.password=starci123 \
  --namespace helm-lab \
  --create-namespace
```
 
| Tham số | Ý nghĩa |
|---------|---------|
| `helm install` | Tạo một Helm release mới |
| `my-redis` | Tên release (dùng để quản lý sau này) |
| `bitnami/redis` | Chart nguồn (format: `repo/chart-name`) |
| `-f redis-values.yaml` | Đọc custom values từ file |
| `--set auth.password=starci123` | Ghi đè giá trị cụ thể qua CLI (ưu tiên cao hơn `-f`) |
| `--namespace helm-lab` | Deploy vào namespace riêng để tổ chức tài nguyên |
| `--create-namespace` | Tạo namespace nếu chưa tồn tại |
 
### 1b. Cài đặt PostgreSQL
 
```bash
helm install my-db bitnami/postgresql \
  -f pg-values.yaml \
  --set auth.password=pgSecurePass123 \
  --set auth.postgresPassword=pgAdminPass456 \
  --namespace helm-lab
```
 
| Tham số | Ý nghĩa |
|---------|---------|
| `--set auth.password` | Password cho user `appuser` (định nghĩa trong pg-values.yaml) |
| `--set auth.postgresPassword` | Password cho superuser `postgres` |
 
### 1c. Kiểm tra trạng thái
 
```bash
# Xem tất cả release
helm list -n helm-lab
 
# Kết quả mong đợi:
# NAME     NAMESPACE  REVISION  STATUS    CHART
# my-redis helm-lab   1         deployed  redis-x.x.x
# my-db    helm-lab   1         deployed  postgresql-x.x.x
 
# Xem Pod đang chạy
kubectl get pods -n helm-lab
 
# Xem Service
kubectl get svc -n helm-lab
```
 
### 1d. Kiểm tra kết nối Redis
 
```bash
# Lấy password Redis
export REDIS_PASSWORD=$(kubectl get secret --namespace helm-lab my-redis -o jsonpath="{.data.redis-password}" | base64 -d)
 
# Chạy Redis CLI trong cluster
kubectl run redis-test --namespace helm-lab --rm -it --image bitnami/redis:latest \
  --env="REDISCLI_AUTH=$REDIS_PASSWORD" \
  --command -- redis-cli -h my-redis-master ping
 
# Kết quả mong đợi: PONG
```
 
### 1e. Kiểm tra kết nối PostgreSQL
 
```bash
# Lấy password PostgreSQL
export POSTGRES_PASSWORD=$(kubectl get secret --namespace helm-lab my-db-postgresql -o jsonpath="{.data.password}" | base64 -d)
 
# Chạy psql trong cluster
kubectl run pg-test --namespace helm-lab --rm -it --image bitnami/postgresql:latest \
  --env="PGPASSWORD=$POSTGRES_PASSWORD" \
  --command -- psql -h my-db-postgresql -U appuser -d appdb -c "\l"
 
# Kết quả mong đợi: Danh sách database, bao gồm "appdb"
```
 
---
 
## 🔄 Bước 2 — Upgrade & Rollback
 
### 2a. Kiểm tra lịch sử hiện tại
 
```bash
helm history my-redis -n helm-lab
```
 
```
REVISION  STATUS    DESCRIPTION
1         deployed  Install complete
```
 
> **Ý nghĩa cột REVISION:**  
> Mỗi lần `helm install` hoặc `helm upgrade` thành công tạo ra một **revision** mới. Revision là snapshot bất biến của toàn bộ trạng thái release (values + rendered manifests). `helm rollback` về revision cụ thể bằng cách re-apply snapshot đó.
 
### 2b. Giả lập lỗi — Upgrade với image không tồn tại
 
Thêm vào `redis-values.yaml`:
 
```yaml
# ĐỪNG COMMIT ĐOẠN NÀY VÀO PRODUCTION
image:
  tag: "99.99.99-this-tag-does-not-exist"  # Tag không tồn tại
```
 
Chạy upgrade:
 
```bash
helm upgrade my-redis bitnami/redis \
  -f redis-values.yaml \
  --set auth.password=starci123 \
  --namespace helm-lab
```
 
### 2c. Quan sát lỗi
 
```bash
# Xem Pod bị lỗi
kubectl get pods -n helm-lab -w
 
# Kết quả mong đợi: STATUS = ImagePullBackOff hoặc ErrImagePull
 
# Xem chi tiết lỗi
kubectl describe pod -n helm-lab -l app.kubernetes.io/name=redis
 
# Kiểm tra lịch sử — revision 2 là "failed"
helm history my-redis -n helm-lab
```
 
```
REVISION  STATUS            DESCRIPTION
1         superseded        Install complete
2         deployed          Upgrade complete    ← Helm vẫn ghi "deployed" nhưng Pod lỗi
```
 
> **Lưu ý:** Helm đánh dấu là "deployed" khi API server chấp nhận manifest. Dùng `--wait` để Helm thực sự chờ Pod healthy.
 
### 2d. Rollback về phiên bản ổn định
 
```bash
# Rollback về revision 1 (phiên bản ổn định)
helm rollback my-redis 1 -n helm-lab
 
# Hoặc rollback về revision trước đó (không cần chỉ định số)
helm rollback my-redis -n helm-lab
```
 
> **Ý nghĩa:** `helm rollback` tạo ra **revision mới** (revision 3) với nội dung giống revision 1. Điều này đảm bảo lịch sử luôn monotonically tăng, không bao giờ xoá revision cũ.
 
### 2e. Xác nhận Rollback thành công
 
```bash
# Pod phải quay lại Running
kubectl get pods -n helm-lab
 
# Lịch sử cho thấy revision 3 = rollback
helm history my-redis -n helm-lab
```
 
```
REVISION  STATUS            DESCRIPTION
1         superseded        Install complete
2         superseded        Upgrade complete
3         deployed          Rollback to 1
```
 
### 2f. (Nice to have) Upgrade với --wait và --timeout
 
```bash
helm upgrade my-redis bitnami/redis \
  -f redis-values.yaml \
  --set auth.password=starci123 \
  --namespace helm-lab \
  --wait \
  --timeout 5m0s
```
 
| Tham số | Ý nghĩa |
|---------|---------|
| `--wait` | Helm chờ đến khi tất cả Pod/Service/Deployment healthy |
| `--timeout 5m0s` | Thời gian tối đa chờ (default: 5 phút) |
 
Nếu timeout, Helm tự động rollback về revision trước (behavior này thay đổi theo `--atomic`).
 
---
 
## 💾 Bước 3 — Tổng kết và Backup cấu hình
 
### 3a. Xuất cấu hình hiện tại (Auto-generate snapshot files)
 
> **Quan trọng:** Các file `current-*.yaml` được **tự động generate** bằng lệnh bên dưới.
> Chạy sau mỗi lần `helm install` hoặc `helm upgrade` để cập nhật snapshot.
 
```bash
# Auto-generate: Lưu values đang dùng của Redis
helm get values my-redis -n helm-lab > current-redis.yaml
 
# Auto-generate: Lưu values đang dùng của PostgreSQL
helm get values my-db -n helm-lab > current-pg.yaml
```
 
> **Lưu ý:** Lệnh `helm get values` yêu cầu release đã tồn tại trong cluster.
> Nếu gặp lỗi `Error: release: not found`, hãy chạy `helm install` trước (xem Bước 1).
 
```bash
# Xem toàn bộ manifest đã render (bao gồm Deployment, Service, ConfigMap...)
helm get manifest my-redis -n helm-lab
helm get manifest my-db -n helm-lab
```
 
### 3b. Xem hướng dẫn sử dụng sau cài đặt
 
```bash
helm status my-redis -n helm-lab
helm status my-db -n helm-lab
```
 
> `helm status` in ra NOTES.txt của chart — thường chứa hướng dẫn kết nối, lệnh test, và thông tin endpoint.
 
### 3c. Hướng dẫn cài đặt lại từ đầu
 
Nếu cần rebuild môi trường từ đầu:
 
```bash
# 1. Thêm repo
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
 
# 2. Tạo namespace
kubectl create namespace helm-lab
 
# 3. Cài Redis
helm install my-redis bitnami/redis \
  -f redis-values.yaml \
  --set auth.password=starci123 \
  --namespace helm-lab
 
# 4. Cài PostgreSQL
helm install my-db bitnami/postgresql \
  -f pg-values.yaml \
  --set auth.password=pgSecurePass123 \
  --set auth.postgresPassword=pgAdminPass456 \
  --namespace helm-lab
 
# 5. Verify
helm list -n helm-lab
kubectl get pods -n helm-lab
```
 
### 3d. Dọn dẹp tài nguyên
 
```bash
# Xoá cả 2 release
helm uninstall my-redis my-db -n helm-lab
 
# Xoá namespace (xoá tất cả tài nguyên còn lại)
kubectl delete namespace helm-lab
 
# Xác nhận sạch
kubectl get all -n helm-lab
```
 
---
 
## 📊 Tổng hợp lệnh tham khảo nhanh
 
| Lệnh | Mô tả |
|------|-------|
| `helm repo add <name> <url>` | Thêm chart repository |
| `helm repo update` | Cập nhật index từ tất cả repo |
| `helm repo list` | Liệt kê repo đã đăng ký |
| `helm search repo <keyword>` | Tìm chart trong repo |
| `helm install <release> <chart> -f values.yaml` | Cài đặt mới |
| `helm upgrade <release> <chart> -f values.yaml` | Nâng cấp release |
| `helm rollback <release> <revision>` | Hoàn tác về revision cụ thể |
| `helm history <release>` | Xem lịch sử revision |
| `helm list` | Liệt kê tất cả release |
| `helm status <release>` | Trạng thái và NOTES của release |
| `helm get values <release>` | Lấy values đang dùng |
| `helm get manifest <release>` | Lấy tất cả Kubernetes manifest |
| `helm uninstall <release>` | Xoá release |
 
---
 
## 🔒 Lưu ý bảo mật
 
1. **Không commit password vào git.** Dùng `--set` trên CLI hoặc Kubernetes Secret + `existingSecret`.
2. **Dùng `helm show values bitnami/redis`** để xem toàn bộ cấu hình có thể tuỳ chỉnh trước khi deploy.
3. **Mọi chart đều từ `https://charts.bitnami.com/bitnami`** — không dùng chart từ nguồn không rõ ràng.
4. **Đặt Resource Limits** trong values.yaml để tránh một Pod chiếm toàn bộ tài nguyên cluster.
---
 
## 🧭 Nice to Have — Artifact Hub
 
Ngoài Bitnami, các repo uy tín khác có thể tìm trên [https://artifacthub.io](https://artifacthub.io):
 
```bash
# Thêm một số repo phổ biến
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
```