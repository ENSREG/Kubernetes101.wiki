### Headless Service

Headless Service 是指不帶有 Cluster IP 的 Service 物件（也就是指描述檔案中 `spec.clusterIP: None` 的 Service 物件），當 Service 物件不存在 Virtual IP 位址時，如果有外部服務訪問 Service 的 Domain name，Kubernetes 會直接回應 Service 對應的 Endpoint 資訊，讓外部服務可以訪問到正確的 Pod。

對於 Headless Service 來說，它與 Service 的最大差別便在於 DNS 解析對應的 IP 上。一般的 Service 會被指派一個與 Service 自身 IP 相關的 A/AAAA 紀錄，而 Headless Service 則會指派一組與 Headless 對應到的 Pod(s) 有關的 A/AAAA 紀錄。
簡單來說：因為 Headless Service 本身沒有 Cluster IP，所以拿它的 Domain name 進行解析的話會取得一組 Pod(s) 的 IP 集合，對應 Pod(s) 的方式就是利用 Kubernetes 內建的 label selector 比較出符合結果的目標。

Headless Service 常用於建立一個 Stateful Set，原因是 Kubernetes 規定 Stateful Set 需要有一個明確的 domain name 提供訪問。

格式如下：
```
$(statefulset_name)-$(ordinal).$(service_name).$(namespace).svc.cluster.local
```
- `statefulset name` 為 Stateful Set 的名稱
- `ordinal` 指 Stateful Set 底下 Pod 的編號（從 `0` 開始遞增）
- `service_name` 為 Headless Service 的名稱
- `namespace` 為 Kubernetes namespace 的名稱，需要注意的是：Stateful Set 與 Headless Service 必須建立在相同的 namespace 下。

### Selectorless Service
文章前面有提到：當我們建立 Cluster IP 類型的 Service，並且搭配 label selector 時，K8S 會為我們建立對應到 Pod 的 Endpoint 物件。
因此，如果我們仍有一些服務尚未搬遷至 Kubernetes，我們也可以建立一個不帶有 label selector 的 Cluster IP，再建立對應的 Endpoint 物件指向外部服務：
```yaml
kind: Service
apiVersion: v1
metadata:
  name: mongodb
  namespace: name
spec:
  ports:
  - port: 30017
    name: mongodb
    targetPort: 30017
```

```yaml
kind: Endpoints
apiVersion: v1
metadata:
  name: mongodb
subsets:
- addresses:
  - ip: 192.168.0.1
  ports:
   - port: 30017
     name: mongod
```