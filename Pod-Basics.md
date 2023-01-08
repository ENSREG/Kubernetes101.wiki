<img width="969" alt="image" src="https://user-images.githubusercontent.com/42661015/211187761-86790cb5-d1d9-4326-9490-e7c924dab87f.png">

Pod 是 Kubernetes 提供的基礎元件，它與一般的容器有諸多相似之處：
- 資源獨立：獨立的 Linux namespaces
- 綁定 Volume
- 優雅退出（Graceful shutdown）
- 支援特權模式（Privileged mode）

它與一般容器的差別為：
- 一個 Pod 可以包含很多個 Container（initContainer、SideCar...）
- 一個 Pod 內的容器會共享 IPC、Network namespace、Volume 等資源
- 能夠做到很細節的資源控制：
  - 控制 CPU 與 Memory 用量
  - 控制 Pod 如何被**排程**（使用 Taint 與 Toleration）
  - Kubernetes 允許開發者使用副本集合（ReplicaSet）一次性建立多個功能相同的 Pod(s)
  - 常見的服務部署模式（藍綠部署、金絲雀部署、滾動部署），搭配 Deployment 可以做到不停機更新、還原至舊版本等功能

### 應用程式如何搬遷至 Kubernetes？
- 使用 Docker 或是 Podman 等容器化解決方案，將應用程式包裝成可供 Kubernetes 使用的 Container Image
- 為應用程式設置合適的配置檔案（一般推薦使用 YAML 定義 Pod、Deployment、Service...等 Kubernetes 物件）
- 嘗試部署至 Kubernetes 並且驗證功能

### 什麼樣的應用程式適合部署至 Kubernetes？
- 無狀態（Stateless）的應用程式
  - 盡可能避免將用戶的狀態儲存至 Memory
  - Kubernetes 提供 [StatefulSet](https://kubernetes.io/zh-cn/docs/concepts/workloads/controllers/statefulset/) 方便用戶部署有狀態的（Statefull）應用程式
- 抽離參數的應用程式（應用程式會讀取 configuration file 進行初始化）
- 支援結構化日誌的應用程式
- 支援 Logging、Metrics、Tracing 的應用程式
- 單一職責的應用程式（大型服務應拆分為多個小服務彼此相互合作）