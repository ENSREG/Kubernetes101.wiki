
<img width="966" alt="image" src="https://user-images.githubusercontent.com/42661015/211576925-5a618f19-bb23-4a33-b591-88091919e5e0.png">

- 由于 K8S 中的 Pod 會重啟，在 Pod 之間使用彼此的 IP 進行訪問是不可行的
- Cluster IP 為 Pod 的反向代理，供叢集內部的 Pod 溝通
- 當我們建立 Cluster IP 類型的 Service，並且搭配 label selector 時，K8S 會為我們建立對應到 Pod 的 Endpoint 物件
  - 因此，如果我們仍有一些服務尚未搬遷至 Kubernetes，我們也可以建立一個不帶有 label selector 的 Cluster IP，再建立對應的 Endpoint 物件指向外部服務