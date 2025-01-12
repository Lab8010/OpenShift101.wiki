# 本ページの目的
このページでは、Red Hat OpenShiftに関する専門用語を列挙します。<BR>
本ページの内容を把握することで、Red Hat OpenShiftブランドの製品への理解をより一層深めることを目的としています。<BR>

# 免責事項
本ページでの解説内容は必要に応じてアップデート、改良を加えていく予定です<BR>

## コンテナ
アプリケーションを実行するために考えられたワークロードの形式<BR>
仮想マシン上でアプリケーションを実行する場合と比較すると、コンテナにはOSが含まれないため、いくつかの利点がある<BR>
(リソース使用量が少ない/読み込む要素が少ないため軽量で起動が高速/容量が小さいのでディスク使用容量が小さい)<BR>

なお、コンテナを使用するアプリケーション環境では、大量のコンテナを実行することがほとんどである<BR>
単体のコンテナは仮想マシンと比較した場合はリソース使用面での優位性は高く見えるが、インフラ全体で見た場合にはコンテナ環境も相応のリソースが必要となる<BR>

## Kubernetes
読み方はクーバネイティス や クバネイティス などいくつか存在する(略称はk8sと表記されることが多い)<BR>
コンテナをオーケストレーションするためのソリューション<BR>
コンテナそのものはあくまでもアプリケーションの実行環境であり、コンテナに対して負荷分散や障害復旧などに関する機能を提供する<BR>

Googleが開発したソフトウェアとして知られており、またオープンソースソフトウェアであることからKubernetesに対して付加価値をつけて提供するベンダーや提供元が登場している<BR>

## Pod
Kubernetesにおける用語の1つであり、コンテナを包含する管理単位<BR>
Kubernetesの制御プレーンは、マニフェストに基づいてPodを展開し、その中にコンテナを含めて管理する<BR>

## クラスター
Kubernetesにおけるクラスターは、コンテナを実行するノード(ワーカーノード)およびControl Plane(制御プレーン)を含んだ集合を指す<BR>
![Kubernetes Cluster](https://kubernetes.io/images/docs/components-of-kubernetes.svg)<BR>

物理サーバーや共有ストレージを組み合わせて構成する『フェイルオーバークラスター』や『HAクラスター』と同義ではない点には注意が必要である<BR>
※但し、上記のような物理クラスター上に、Kubernetesのクラスターが展開される設計もあるため、会話の中でクラスターという用語を使用する場合はどのレイヤーの話であるかを明確化する必要がある

## ノード
ワークロードを実行するホスト
ドキュメントによっては次のような呼称を使用される場合もある
* ワーカーノード
* ワークロードコントローラー

### Red Hat OpenShift
Red Hat OpenShiftは、純正のKubernetesに対して、Red Hatが提供するサービスおよびエンタープライズ環境において必要とされる様々なソフトウェアがセットになっているKubernetesディストリビューション

## マニフェスト
日本語では、**宣言型**と言われる。ITインフラにおける宣言型アーキテクチャでは、理想的な状態を示すファイル(マニフェストファイル)を用いて環境に対してそれを適用する。<BR>
Kubernetesを使用する環境では、コンテナを管理する際にマニフェストファイルを作成し、その内容に基づいてコンテナを実行する<BR>

マニフェストの例として、
* NGINXという名前のコンテナイメージを使用すること
* コンテナにはコンテナ名に⚪︎⚪︎という名前にすること
* メモリ利用可能上限を⚪︎⚪︎MiBとすること
* 上記の条件のコンテナのレプリカを3つ展開すること

```yamlapiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3 # レプリカ
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: ◯◯ # コンテナ名
        image: nginx:latest
        resources:
          limits:
            memory: "◯◯Mi" # メモリ上限
```

## YAML
読み方はヤムル<BR>
データを取り扱うためのファイルフォーマットおよびファイルの拡張子である(.yaml または .yml)<BR>
[YAMLとは - Red Hat](https://www.redhat.com/ja/topics/automation/what-is-yaml)

データ管理のためのフォーマットとしてJSONやXMLなども存在するが、YAMLの特徴は可読性の高さ(人間にとって読みやすい)である<BR>
Red Hatの製品では、AnsibleにおけるPlaybook(IaC構成管理のためのファイル)やOpenShiftにおけるマニフェストファイル(リソースの展開のための定義)に使用されている

## Operator
Kubernetesに対してカスタムリソースを使用できるようにしてくれる仕組み<BR>
[Kubernetes Operator とは- Red Hat](https://www.redhat.com/ja/topics/containers/what-is-a-kubernetes-operator)

ユーザーは、任意のOperatorを追加することでKubernetes環境で使用可能な機能を増やすことができる<BR>
純正のKubernetesに対してRed Hatが選定した複数のOperatorを実装して提供しているものが、Red Hat OpenShiftである

## RHEL Core OS
略称はRHCOS
Red Hat OpenShift環境で使用されているOSであり、コンテナ実行のために最適化および改良されたRHELがベースとなっているOS<BR>
本製品の前身や背景には、Core OSやCoreOS Container Linux、Red Hat Atomic Hostなどがあるが、詳細は以下のリンクを参照ください<BR>
[CoreOS および CoreOS Container Linux とは何だったのか - Red Hat](https://www.redhat.com/ja/technologies/cloud-computing/openshift/what-was-coreos)<BR>
[Red Hat Unveils Roadmap for CoreOS Integration with Red Hat OpenShift - Red Hat](https://www.redhat.com/en/about/press-releases/red-hat-unveils-roadmap-coreos-integration-red-hat-openshift)


## OpenShift Virtualization
### KubeVirt
![KubeVirt](https://kubevirt.io/assets/images/KubeVirt_logo_color.svg)<BR>
Kubernetes環境上に仮想マシン環境を再現するためのプロジェクトおよびソフトウェア<BR>
Red Hat OpenShift Virtualizationは、KubeVirtのダウンストリームに位置する<BR>
[KubeVirt](https://kubevirt.io/)

### KVM

### QEMU
