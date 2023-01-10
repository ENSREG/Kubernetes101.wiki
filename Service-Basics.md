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
1\. Cluster IP

Cluster IP 為 Pod 的反向代理，供叢集內部的 Pod 溝通

2\. NodePort

與 Cluster IP 相似，兩者間最大的不同為 NodePort 允許外部流量進入 Kubernetes 的 Service，再經過 Service 傳入 Pod 中。

3\. LoadBalancer

4\. ExternalName

## Service Discovery

### Headless Service

Headless Service 是指不帶有 Cluster IP 的 Service 物件（也就是指描述檔案中 `spec.clusterIP: None` 的 Service 物件），當 Service 物件不存在 Virtual IP 位址時，如果有外部服務訪問 Service 的 Domain name，Kubernetes 會直接回應 Service 對應的 Endpoint 資訊，讓外部服務可以訪問到正確的 Pod。

對於 Headless Service 來說，它與 Service 的最大差別便在於 DNS 解析對應的 IP 上。一般的 Service 會被指派一個與 Service 自身 IP 相關的 A/AAAA 紀錄，而 Headless Service 則會指派一組與 Headless 對應到的 Pod(s) 有關的 A/AAAA 紀錄。
簡單來說：因為 Headless Service 本身沒有 Cluster IP，所以拿它的 Domain name 進行解析的話會取得一組 Pod(s) 的 IP 集合，對應 Pod(s) 的方式就是利用 Kubernetes 內建的 label selector 比較出符合結果的目標。

### 應用程式的搬遷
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