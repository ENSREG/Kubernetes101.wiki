<img width="966" alt="image" src="https://user-images.githubusercontent.com/42661015/211579855-b7f0efc5-40fa-42a5-b27e-fbfb962130d1.png">

Kubernetes 中的 Pod 與 Docker Container 一樣，會有屬於自己的 network namespace。因此，在不做任何額外設定的前提下，不管是非 Kubernetes 服務還是存在於 Kubernetes 中的服務都無法存取 Pod 提供的網路服務。

看到這裡，你可能會對上面那張圖片有疑問：**為什麼 Kubernetes 需要為 Service 建立一個 Virtual IP 呢？Pod 不是已經有 IP 了嗎？**
原因是 K8S 中的 Pod 有可能會因為各種狀況重啟、改變狀態，開發者無法確保 Pod 的 IP 是保持不變的。因此，在 Pod 之間使用彼此的 IP 進行訪問是不可行的。

此外，當我們透過 `kubectl apply -f svc.yaml` 建立一個 Service，並且 Kubernetes 成功使用 service 描述檔案提供的 label 資訊選擇到符合結果的 Pod 時，Kubernetes 會為符合結果的 Pod 建立對應的 Endpoint 物件，該物件會紀錄 Pod 的 IP 位址以及對應的 Port。


### Service 的種類
1. Cluster IP
  - Cluster IP 為 Pod 的反向代理，供叢集內部的 Pod 溝通
2. NodePort
3. LoadBalancer
4. ExternalName

### Headless Service

Headless Service 是指不帶有 Cluster IP 的 Service 物件（也就是指描述檔案中 `spec.clusterIP: None` 的 Service 物件），當 Service 物件不存在 Virtual IP 位址時，如果有外部服務訪問 Service 的 Domain name，Kubernetes 會直接回應 Service 對應的 Endpoint 資訊，讓外部服務可以訪問到正確的 Pod。

### 應用程式的搬遷
文章前面有提到：當我們建立 Cluster IP 類型的 Service，並且搭配 label selector 時，K8S 會為我們建立對應到 Pod 的 Endpoint 物件。
因此，如果我們仍有一些服務尚未搬遷至 Kubernetes，我們也可以建立一個不帶有 label selector 的 Cluster IP，再建立對應的 Endpoint 物件指向外部服務