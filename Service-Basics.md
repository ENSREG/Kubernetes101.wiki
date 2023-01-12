<img width="966" alt="image" src="https://user-images.githubusercontent.com/42661015/211579855-b7f0efc5-40fa-42a5-b27e-fbfb962130d1.png">

Kubernetes 中的 Pod 與 Docker Container 一樣，會有屬於自己的 network namespace。因此，在不做任何額外設定的前提下，非 Kubernetes 服務無法存取 Pod 提供的網路服務。

看到這裡，你可能會對上面那張圖片有疑問：**為什麼 Kubernetes 需要為 Service 建立一個 Virtual IP 呢？Pod 不是已經有 IP 了嗎？**
原因是 K8S 中的 Pod 有可能會因為各種狀況重啟、改變狀態，開發者無法確保 Pod 的 IP 是保持不變的。因此，在 Pod 之間使用彼此的 IP 進行訪問是不可行的。

> 筆者補充：
> 文章中提到的 Virtual IP 又稱為 Cluster IP，與 Kubernetes 相關的文件可能會混用這兩個名詞。

此外，當我們透過 `kubectl apply -f svc.yaml` 建立一個 Service，並且 Kubernetes 成功使用 service 描述檔案提供的 label 資訊選擇到符合結果的 Pod 時，Kubernetes 會為符合結果的 Pod 建立對應的 Endpoint 物件，該物件會紀錄 Pod 的 IP 位址以及對應的 Port。

### Kubernetes 如何轉發 Service 的流量？

前面所述的 Service 與 Endpoint 其實是非常抽象的概念。實際上，Kubernetes 會仰賴 kube-proxy 做到流量的轉發。
而 kube-proxy 支援多種工作模式，包含：
- User space proxy mode
- Iptables proxy mode
- Ipvs proxy mode

> 筆者補充：
> kube-proxy 的工作模式並非本章主題，文件中會有專門的章節介紹 kube-proxy。

## Service 的種類

### 1. Cluster IP

<img width="966" alt="image" src="https://user-images.githubusercontent.com/42661015/212045360-57b844c3-87f9-4742-a240-919370ed5170.png">


- Cluster IP 為 Pod 的反向代理，供叢集內部的 Pod 溝通
- 如果客戶端 Pod 與 Service 處於同一個 namespace，那麼可以使用 `http://<service_name>` 呼叫服務
- 反之，如果處於不同的 namespace，則需要使用 `<service_name>.<namespace_name>.svc.cluster.local`

### 2. NodePort

<img width="966" alt="image" src="https://user-images.githubusercontent.com/42661015/212093208-114b050d-b493-4133-b317-33d192f57363.png">


與 Cluster IP 相似，兩者間最大的不同為 NodePort 允許外部流量進入 Kubernetes 的 Service，再經過 Service 傳入 Pod 中。

### 3. LoadBalancer

### 4. ExternalName

## Service Discovery

