
<img width="966" alt="image" src="https://user-images.githubusercontent.com/42661015/211576925-5a618f19-bb23-4a33-b591-88091919e5e0.png">

Kubernetes 中的 Pod 與 Docker Container 一樣，會有屬於自己的 network namespace。因此，在不做任何額外設定的前提下，不管是非 Kubernetes 服務還是存在於 Kubernetes 中的服務都無法存取 Pod 提供的網路服務。

看到這裡，你可能會對上面那張圖片有疑問：**為什麼 Kubernetes 需要為 Service 建立一個 Virtual IP 呢？Pod 不是已經有 IP 了嗎？**
原因是 K8S 中的 Pod 有可能會因為各種狀況重啟、改變狀態，開發者無法確保 Pod 的 IP 是保持不變的。因此，在 Pod 之間使用彼此的 IP 進行訪問是不可行的。

- Cluster IP 為 Pod 的反向代理，供叢集內部的 Pod 溝通
- 當我們建立 Cluster IP 類型的 Service，並且搭配 label selector 時，K8S 會為我們建立對應到 Pod 的 Endpoint 物件
  - 因此，如果我們仍有一些服務尚未搬遷至 Kubernetes，我們也可以建立一個不帶有 label selector 的 Cluster IP，再建立對應的 Endpoint 物件指向外部服務