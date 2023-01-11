Kubernetes 101：一本嘗試用 100+ 圖片解釋 Kubernetes 的技術文件。

## 前言

作者接觸 Kubernetes 已經有一年多的時間，我認為在學習 Kubernetes 最難的地方在於它複雜的設計以及架構。
對於入門等級的開發者來說，要耐著性子觀看 Kubernetes 的官方文件並且同時把這些概念烙印在腦海裡幾乎是不可能的。
因此，筆者製作了一張張圖片方便自己也方便各位快速的帶過所有 Kubernetes 的相關知識，如果你跟筆者一樣常常忘記某些元件背後的概念，那我相信這份文件非常適合你！

### 這本書適合誰？
首先，這本書並不適合：
- 沒有實際操作過 Kubernetes 的使用者
- 對 Container 技術不熟的使用者
- 沒有網路基礎的使用者

原因是 Kubernetes 的官方教材已經詳細整理了 Kubernetes 的入門知識與實務基礎，筆者不需要花時間再寫一份（不如官方文件）的文件。
我會將這本書推薦給已經能夠動手操作 Kubernetes 且可以在上面部署簡單服務的朋友，透過簡單的圖片可以幫助大家快速熟記 Kubernetes 的核心知識。
所以這份文件不會有密密麻麻的 YAML 檔案教你如何部署服務至 Kubernetes。

## 目錄

#### Pod 基礎
🤔 Pod 是什麼？

🤔 Pod 有關的最佳實務
- [連結](https://github.com/ENSREG/learn-k8s-from-figure/wiki/Pod-Basics)
#### Infra Container
🤔 Kubernetes 如何建立 Pod 所需的 network namespace？
- [連結](https://github.com/ENSREG/learn-k8s-from-figure/wiki/Infra-Container)
#### Kubernetes 中的探針
🤔 如何檢測 Pod 的狀態並且自動重啟

🤔 如何確保 Pod 已經準備就緒？

🤔 如果 Pod 當中運作的應用程式在容器就緒後仍需要一段時間初始化，我該怎麼做？
- [連結](https://github.com/ENSREG/learn-k8s-from-figure/wiki/Probes)

#### ReplicaSet 介紹
🤔 為什麼需要 Replica（副本）

🤔 如何建立 Pod 的 Replica（副本）
#### Deployment 介紹
🤔 什麼是 Deployment

🤔 使用 Deployment 的好處是什麼？

🤔 Deployment 存在的意義是什麼？

#### StatefulSet 介紹
🤔 Kubernetes 如何部署 Stateful Application（有狀態的服務）

🤔 StatefulSet 的限制

🤔 使用 StatefulSet 的一些觀念誤區

#### Service 基礎概念
🤔 為什麼需要 Service

🤔 Service 基礎工作原理

🤔 Service 種類
- [連結](https://github.com/ENSREG/Kubernetes101/wiki/Service-Basics)
#### Service 進階觀念
🤔 Headless Service 是什麼？用在哪？

🤔 Selectorless Service 是什麼？用在哪？

- [連結](https://github.com/ENSREG/Kubernetes101/wiki/Service-Advance)