# GPUインフラ / Kubernetes GPU 学習リンク集

AIインフラエンジニア向けの学習で紹介されたリンクを、後から見返してそのまま学習に使える形に整理した資料集です。
単なるリンク集ではなく、各リンクに「学べること」「読む価値・目的」「優先度」を付けています。

- 収録数: 30件（2026-11-25に11件、2026-11-26に6件、2026-12-08に1件、2026-12-09に11件、2026-12-10に1件を追加。ほかに既存項目へ統合したURLが1件）
- URL確認日: 2026-11-25（11件）/ 2026-11-26（追加7件）/ 2026-12-08（追加1件）/ 2026-12-09（追加11件）/ 2026-12-10（追加1件）— いずれも実際にアクセスしてタイトルと内容を確認済み
- 出典の会話: サイドチャット「AIインフラエンジニア向け GPUサーバー 学習計画」（2026-11-20 / 2026-11-22紹介分）+ 2026-11-26・2026-12-08・2026-12-09・2026-12-10にユーザーが直接指定したリンク（2026-12-09分には Xの投稿 @Jerry_fsy 経由のAnthropic技術ブログ10件を含む）
- 重複チェック: 初回追加時点でこのリポジトリには README.md のみで重複なし。2026-11-26追加分では、vLLM Quickstart の stable版（Online Serving節）が既存項目と同ページだったため、新規項目にせず既存項目へURLを統合した

## 優先度の凡例

- **高**: 学習順序の本線。先に読む／ハンズオンで参照する
- **中**: 本線の理解が進んだ段階で読む、または特定テーマのときに参照する
- **低**: 参考資料（今回は該当なし）

## おすすめの読む順番

1. GPUs on Kubernetes Explained (2026) で全体像を通す
2. Kubernetes公式 Schedule GPUs で答え合わせをする
3. AI Factory Operations Lab で GPUなしハンズオン（Build / Break / Diagnose）を回す
4. NVIDIA GPU Operator 公式手順と The New Stack の比較で、導入方式（Device Plugin単体か Operatorか）を判断できるようにする
5. vLLM Quickstart で推論サービングを動かし、GPU Monitoring で監視の型を身につける
6. RunPod の2件は、単体GPUサーバー運用に戻るときの参照用

---

## 1. Kubernetes × GPU：基礎とアーキテクチャ

### GPUs on Kubernetes Explained (2026): Device Plugin, MIG, Time-Slicing, DRA

- URL: https://www.ajayk.sh/blog/gpus-on-kubernetes-explained-2026/
- 種別: 解説ブログ（英語）
- 学べること: PodがGPUを掴むまでの流れ（Device Plugin が `nvidia.com/gpu` を広告し、Schedulerが整数として数える仕組み）、GPU Operatorが入れる部品一式、MIG / Time-Slicing / MPS の共有方式の違い、DRA（Dynamic Resource Allocation）、Kueueによる公平なキューイング
- 読む価値・目的: Kubernetes GPUの総合解説として会話で「まずこれ」とされた1本。2026年時点の内容まで追随しており、アーキテクチャの全体像を1本で通せる
- 優先度: **高**

### Schedule GPUs | Kubernetes（公式）

- URL: https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/
- 種別: 公式ドキュメント（英語）
- 学べること: Device Pluginの公式な仕組み、GPUは `limits` にだけ書くルール（requestsとlimitsは同値、requests単独は不可）、GPU種別が違うノードのラベル付けとスケジューリング、Node Feature Discoveryによる自動ラベル付け
- 読む価値・目的: 民間解説の「答え合わせ」用。試験や実務で迷ったら最終的にここに戻る
- 優先度: **高**

### Multi-Tenancy, Resource Quotas, and Cost Allocation（Kinda Technical）

- URL: https://kindatechnical.com/mlops-guide/multi-tenancy-resource-quotas-and-cost-allocation.html
- 種別: 実務ガイド（英語）
- 学べること: 複数MLチームでGPUクラスタを共有するときの Namespace 分離、ResourceQuota / LimitRange、PriorityClassによる優先度付きGPUスケジューリング、チーム別コスト配分（チャージバック）
- 読む価値・目的: 単一チームの構築ができるようになった次の段階「共有クラスタの運用設計」の資料
- 優先度: **中**
- 注意: 会話では「Kubernetes for ML: GPU Scheduling, Operators, and Autoscaling」というタイトルで紹介されましたが、2026-11-25に実際に開くと、このURLの実ページは上記のマルチテナンシー／クォータ／コスト配分の記事でした。内容はGPU共有運用に有用なため、実タイトルで収録しています

---

## 2. GPU Operator / Device Plugin：導入と設計判断

### Installing the NVIDIA GPU Operator（NVIDIA公式）

- URL: https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/getting-started.html
- 種別: 公式ドキュメント（英語）
- 学べること: GPU Operatorの前提条件、Helmでの導入手順、導入後の確認（Pod状態、ClusterPolicy の ready 確認、`nvidia.com/gpu` の Allocatable 確認）、CUDAサンプルとJupyterでの動作確認、主要なカスタマイズオプション（CDI有効化など）
- 読む価値・目的: ハンズオンで実際に手を動かすときの手順書そのもの。方式B（ドライバ／Toolkitをホスト先行導入し、Operator側で無効化する構成）を組むときも、オプションの意味はここで確認する
- 優先度: **高**

### GPU Orchestration in Kubernetes: Device Plugin or GPU Operator?（The New Stack）

- URL: https://thenewstack.io/gpu-orchestration-in-kubernetes-device-plugin-or-gpu-operator/
- 種別: 解説記事（英語）
- 学べること: Device Plugin単体とGPU Operatorの設計思想の違い、それぞれが向く場面（小規模・管理済みノードイメージならPlugin単体、大規模・本番・異種混在ならOperator）、機能比較表
- 読む価値・目的: 「Plugin単体でいいのか、Operatorが要るのか」という設計判断の根拠を持つための資料。k3s + GPU Operatorで詰まった経験（containerd設定の所有権争い）を一般論として理解し直すのにも役立つ
- 優先度: **高**

### NVIDIA GPU Operator（Leet's CUDA）

- URL: https://www.leetscuda.com/learn/gpu-operator
- 種別: 解説ページ（英語）
- 学べること: GPU Operatorが各GPUノードへ展開するDaemonSet群の図（driver / container-toolkit / device-plugin / gpu-feature-discovery / dcgm-exporter）、Operatorパターンの考え方、GPU Feature Discoveryが付けるノードラベル、MIGプロファイルの例、DCGMメトリクスの基本
- 読む価値・目的: Operatorの「中身の図」が一番分かりやすい入門解説。公式ドキュメントを読む前の下地作りに向く
- 優先度: **中**

### Using NVIDIA vGPU — NVIDIA GPU Operator（公式、2026-11-26追加）

- URL: https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/install-gpu-operator-vgpu.html
- 種別: 公式ドキュメント（英語）
- 学べること: Kubernetes上で NVIDIA vGPU を使うためのGPU Operator導入手順。vGPUホストドライバやライセンス（CLS / DLS、クライアント設定トークン）などの前提条件、ゲストドライバのコンテナイメージのビルドとプライベートレジストリへのpush、ライセンス情報のSecret化、HelmでのOperator導入まで
- 読む価値・目的: GPU共有の3方式（MIG＝物理で切る、vGPU＝仮想で作る、Time-Slicing＝時間で貸す）のうち、vGPUを実際にKubernetesで構成する段になったら読む手順書。ライセンスとドライバイメージの自前ビルドが前提になる点が、通常のOperator導入との大きな違い
- 優先度: **中**

---

## 3. GPUインフラ運用：監視

### GPU Monitoring for ML: nvidia-smi, DCGM, and Production Observability Guide（Spheron）

- URL: https://www.spheron.network/blog/gpu-monitoring-for-ml/
- 種別: 実務ガイド（英語）
- 学べること: `nvidia-smi` の実用コマンド（`dmon` / `pmon` / `--query-gpu` のCSV出力）、PyTorch側のメモリプロファイリング、DCGM Exporter → Prometheus → Grafana の本番監視構成、主要DCGMメトリクスとアラート閾値（VRAM 90%超、温度83℃超、XIDエラーなど）
- 読む価値・目的: 「nvidia-smiは入口、本番はDCGM」という運用フェーズ全体像がコマンド付きでまとまっている。NCA-AIIOの運用分野（DCGM、XID、ECC）の実務側の裏付けにもなる
- 優先度: **高**

---

## 4. GPUサーバー単体運用：RunPod

### Storage options - RunPod Documentation（公式）

- URL: https://docs.runpod.io/pods/storage/types
- 種別: 公式ドキュメント（英語）
- 学べること: RunPodの4種ストレージ（Container disk / Volume disk / Network volume / Global volume）の永続性・マウント先・料金・向き不向きの比較。Stopで消えるもの、Terminateで消えるもの、Podと独立して残るものの違い
- 読む価値・目的: 単体GPUサーバー運用の最初に押さえる「データが消える／課金が続く」事故防止の基本。Kubernetesの PV / PVC の考え方との対比でも理解が深まる
- 優先度: **中**

### Network volumes - RunPod Documentation（公式）

- URL: https://docs.runpod.io/storage/network-volumes
- 種別: 公式ドキュメント（英語）
- 学べること: Network Volumeの作り方とPodへの付け方（デプロイ時にしか付けられない制約）、Serverless / Instant Clustersでの使い方、S3互換API、ボリューム間の移行方法と料金
- 読む価値・目的: モデルやデータセットをPodを作り直しても残すための実務手順。RunPodで学ぶときの永続化の本線
- 優先度: **中**

---

## 5. vLLM / LLM推論サービング

### Quickstart - vLLM（公式）

- URL: https://docs.vllm.ai/en/v0.24.0/getting_started/quickstart/
- URL（stable版、2026-11-26追加）: https://docs.vllm.ai/en/stable/getting_started/quickstart/#online-serving
- 種別: 公式ドキュメント（英語）
- 学べること: vLLMのインストール、オフラインのバッチ推論（`LLM` / `SamplingParams`）、OpenAI互換APIサーバーの起動（`vllm serve`）、Completions / Chat Completionsの叩き方、Attentionバックエンドの選び方。stable版の `#online-serving` は Online Serving 節への直接リンク
- 読む価値・目的: 推論サービングのハンズオン入口。RunPodやKubernetes上でvLLMを動かすときの原点になる手順
- 優先度: **高**
- 注意: 最初のURLは v0.24.0 に固定された版、2本目は常に最新を指す stable版です。同じページのため、2026-11-26登録分では新規項目にせずここへ統合しました。手順の再現には版固定、最新仕様の確認には stable を使うこと

### vLLM Production Stack（vllm-project、2026-11-26追加）

- URL: https://github.com/vllm-project/production-stack#step-by-step-tutorials
- 種別: GitHubリポジトリ / チュートリアル集（英語）
- 学べること: vLLMをKubernetes上で本番運用するためのリファレンス構成。Helmでのデプロイ、Step-by-Stepチュートリアル（主要クラウドへの展開、最小構成、カスタマイズ、モデルの読み込み、KVキャッシュオフロード＝LMCache）、リクエストルーター（KVキャッシュ再利用を狙う振り分け）、Prometheus + Grafana のダッシュボード（TTFT、実行中／待ちリクエスト数、GPU KV使用率など）
- 読む価値・目的: 単体の `vllm serve` から一歩進み、「Kubernetes上で複数台のvLLMを本番サービングする」段階の標準形を学ぶ資料。今のハンズオン（k3s + vLLM単体）の次の行き先に当たる
- 優先度: **高**

### Benchmark CLI - vLLM（公式、2026-11-26追加）

- URL: https://docs.vllm.ai/en/stable/benchmarking/cli/#model-forward-benchmark
- 種別: 公式ドキュメント（英語）
- 学べること: `vllm bench` による性能計測。サービングベンチマーク（`vllm bench serve`）での TTFT / TPOT / ITL / スループットの測り方と指標の定義、結果の保存と可視化、カスタムデータセットでの計測、モデル単体の forward 計測（`vllm bench forward`、アンカー指定先）
- 読む価値・目的: 「動いた」の次に必要な「測れるようになる」ための公式手順。AI Factory Operations Lab の負荷計測テーマや、GCEハンズオンの仕上げ（vLLMの応答と性能の確認）と直結する
- 優先度: **高**

### Nano-vLLM（GeeeekExplorer、2026-11-26追加）

- URL: https://github.com/GeeeekExplorer/nano-vllm
- 種別: GitHubリポジトリ（英語、約1,200行のPython実装）
- 学べること: vLLMをゼロから軽量に再実装したコードを読むことで、推論エンジンの中身（Prefix caching、Tensor Parallelism、Torch compilation、CUDA graph など）が最小構成でどう実現されているか
- 読む価値・目的: ブラックボックスとして使う段階から、エンジン内部の仕組みをコードで追う段階へ進むための教材。LLM内部の学習（KVキャッシュ、PagedAttention）と実装をつなぐ位置づけ
- 優先度: **中**

### KV Cache Deep Dive（NTT DOCOMO BUSINESS / Speaker Deck、2026-12-08追加）

- URL: https://speakerdeck.com/nttcom/kv-cache-deep-dive
- 種別: 発表スライド33枚（日本語、沖縄クラウドネイティブ勉強会2026、発表者: Kota Tsuyuzaki）
- 学べること: KVキャッシュの深掘り。Prefill / Decode と TTFT / ITL の関係、KVキャッシュのサイズ計算式（2 × layer数 × KV head数 × head次元 × byte数 × token数）と実測例、Coding Agentのように長いprefixを再送するワークロードでの再利用効果、vLLM（BlockPool＋ブロックハッシュ）と SGLang（Radix Tree）の管理方式の違い、Hybrid Modelで KV と一緒に必要になる Recurrent State（GDN State）、Prefill / Decode 分離（P/D Disaggregation）、GPU HBMを越えるオフロード（LMCache、SGLang HiCache + Mooncake、KVCR、vLLM Native Offloading）と TTFT への効果、NVIDIA Dynamo の KV Router と llm-d のルーティング。対象バージョンは 2026年11月時点の vLLM v0.34.0 / SGLang v0.5.23 など
- 読む価値・目的: KVキャッシュを「推論を速くする仕組み」から「GPUメモリとネットワークを設計する対象」として捉え直すための資料。Production Stack や Benchmark CLI と並ぶ、推論サービングの最適化フェーズの本線。ユーザー本人が読んで「いい内容だった」と評価した1件
- 優先度: **高**
- 状態: 読了（2026-12-08にユーザーが登録依頼とあわせて報告）

---

## 6. AIインフラ総合ハンズオン（2026-11-25 追加）

### AI Factory Operations Lab

- URL: https://ld-singh.github.io/ai-factory-ops-lab/
- 種別: ハンズオン教材サイト（英語、GitHub: ld-singh/ai-factory-ops-lab）
- 学べること: GPUを持たずに学ぶGPUインフラ運用。kind + KWOK の疑似GPUフリートで「GPU PodがPendingになる原因診断」、KAI Scheduler / Volcano のキューとgang scheduling、HAMiによるGPU共有、Slurm（疑似GRES）、Prometheus / Grafana + 疑似DCGMでの監視とアラート、vLLM指標（TTFT / goodput / KVキャッシュ）でのSLO設計、ノードのプロビジョニングから廃止までのライフサイクル。最終章のみ実GPU（1台レンタル、$5-10程度）で実機検証する構成
- 読む価値・目的: 「Build（構築）→ Break（わざと壊す）→ Diagnose（診断）→ Prove（証拠を残す）」という運用者の型で学べるのが特徴。GCEハンズオンで実際に詰まったPending診断や監視のテーマが、課金なしのシミュレーションで先に練習できる。NCA-AIIOの弱点（Slurm、BCM式の運用ライフサイクル）の補強にも直結する
- 優先度: **高**
- 備考: 共有時のURLには `?utm_source=chatgpt.com` が付いていましたが、資料集にはパラメータなしの正規URLで収録しています（2026-11-25に両方とも同じページが開くことを確認済み）

---

## 7. CUDA / GPUプログラミング基礎（2026-11-26追加）

### CUDA Programming Guide（NVIDIA公式）

- URL: https://docs.nvidia.com/cuda/cuda-programming-guide/index.html
- 種別: 公式ドキュメント（英語）
- 学べること: CUDAのプログラミングモデル全体像。Part 1は言語に依存しないモデル解説（開発者でなくてもGPUの実行の仕組みが分かる）、Part 2でC++ / PythonでのGPUプログラミング基礎、Part 3以降でマルチGPU、CUDA Graphs、Unified Memoryなどの高度な機能とリファレンス
- 読む価値・目的: インフラ運用が主軸でも、「コンテナの中で何が実行されているか」の土台になる公式の原典。全部を読む資料ではなく、CUDAカーネルやメモリの話で疑問が出たときに引く辞書として置く
- 優先度: **中**

---

## 8. 実事例：大規模LLM推論サービング（2026-11-26追加）

### Launching a trillion-parameter model at Sakana AI（Modal）

- URL: https://modal.com/blog/sakana-case-study
- 種別: 事例ブログ（英語、2026-10-23公開）
- 学べること: 約1兆パラメータのMoEモデル（Sakana Namazu）を本番APIとしてサービングした最適化の実例。NVFP4量子化（日本語性能を保つための選択的量子化とキャリブレーション）、投機的デコーディング用のドラフトモデルの学習（生トークンIDで学習させる工夫）、CPU-GPU同期ストールの除去などのカーネルレベルの性能改善、KV-awareルーターによるTTFT改善、オンデマンドGPUでの容量計画
- 読む価値・目的: 量子化、投機的デコーディング、KVキャッシュ、テンソル並列といった学習済みの概念が、本番の推論基盤でどう効くかを具体例で結びつける読み物。vLLM運用の先にある「大規模サービングの最適化」の姿が見える
- 優先度: **中**

---

## 9. AIエージェント開発（2026-12-09追加）

### Agent Harness Engineering: Build an agent by wrapping an LLM with a harness（DeepLearning.AI）

- URL: https://www.deeplearning.ai/courses/agent-harness-engineering
- 種別: 短期オンラインコース（英語、2026-11-30公開、講師: Andrew Ng / Rohit Prasad）
- 学べること: Agent harness（LLMをループで呼び、ツール実行や次の行動をLLMに決めさせる「LLMを包むコード」）の設計パターン。リクエスト→応答→ツールコールのループ追跡、コーディングエージェントとカスタマーサポートエージェントの違い（主に指示とツール）、オープンソースの OpenWorker Harness SDK を使ったファイル整理エージェントの構築、ツールコールへのガードレール（APIキーをLLMに渡さない、機密ファイルの移動は承認制）、ユーザーの好みを覚えるメモリとコンテキスト圧縮（context compaction）、ガイド付きの Practice Build
- 読む価値・目的: このリンク集では初めての「LLMの利用側（エージェント開発）」の資料。推論基盤を運用する側から見ると、エージェントがなぜ長いコンテキストと大量のツールコールを生むのか（KV Cache Deep Dive の Coding Agent の話と対になる）を理解する材料になる。NCA-AMADの Agentic AI 分野とも対応する
- 優先度: **中**

以下10件は、Xの投稿（Jerry Fang @Jerry_fsy、2026-12-08）「Anthropic技術ブログのおすすめ10篇」経由で2026-12-09に追加したもの。投稿内の分類（AI Agent向け5件／Agent Infra向け5件）の順で並べています。

### Building effective AI agents（Anthropic、2026-12-09追加）

- URL: https://www.anthropic.com/research/building-effective-agents
- 種別: 技術ブログ（英語、Anthropic Engineering）
- 学べること: Workflow（決められたコードパスでLLMとツールを編成）と Agent（LLM自身が手順とツール使用を動的に決める）の区別、過度な設計を避け単純な構成から始める原則、5つのWorkflowパターン（Prompt chaining、Routing、Parallelization、Orchestrator-workers、Evaluator-optimizer）とそれぞれの適用場面
- 読む価値・目的: エージェント設計の第一原理を押さえる出発点。以後の9件すべての土台になる
- 優先度: **高**
- 備考: 投稿内分類は「AI Agent向け」。ページ冒頭に、ツール事情は2024年12月時点から変わっており現行の考え方は Managed Agents 側を参照、との注記あり

### Effective context engineering for AI agents（Anthropic、2026-12-09追加）

- URL: https://www.anthropic.com/research/effective-context-engineering-for-ai-agents
- 種別: 技術ブログ（英語、Anthropic Engineering）
- 学べること: プロンプトエンジニアリングの次段階としての「コンテキストエンジニアリング」。Context Rot（コンテキスト腐化）と注意予算（attention budget）の考え方、Just-in-Time（必要なときに必要な情報だけを取りに行く検索）、Compaction（圧縮）、構造化ノート、サブエージェントによるコンテキスト分離など、長時間タスク向けの実践策
- 読む価値・目的: エージェントがトークンをどう消費するかの仕組みの理解は、推論基盤側のKVキャッシュやコンテキスト長の設計と直結する
- 優先度: **高**
- 備考: 投稿内分類は「AI Agent向け」

### Writing effective tools for AI agents（Anthropic、2026-12-09追加）

- URL: https://www.anthropic.com/research/writing-tools-for-agents
- 種別: 技術ブログ（英語、Anthropic Engineering）
- 学べること: エージェント向けツールの設計論。人間向けAPIではなくモデル視点で設計すること、ツールの統合と絞り込み、名前空間による境界付け、高信噪比の返り値とエラー情報、トークン効率の最適化、評価（eval）でツールを改善する回し方
- 読む価値・目的: ツールの設計品質がエージェントの成功率とトークンコストを決める、という実務の勘所を学ぶ
- 優先度: **中**
- 備考: 投稿内分類は「AI Agent向け」

### How we built our multi-agent research system（Anthropic、2026-12-09追加）

- URL: https://www.anthropic.com/research/multi-agent-research-system
- 種別: 技術ブログ（英語、Anthropic Engineering）
- 学べること: 本番のマルチエージェントResearch機能の復盤。Orchestrator-Worker 構成での分担、並列サブエージェントが単一コンテキストの限界をどう超えるか、性能の分散の大部分をトークン使用量が説明すること、マルチエージェントはチャットの約15倍のトークンを消費するというコスト面の実測
- 読む価値・目的: 生産級マルチエージェントの「完成度・効率・コスト」のトレードオフを実例で学ぶ。トークン消費の桁感は推論基盤の容量設計にも効く
- 優先度: **中**
- 備考: 投稿内分類は「AI Agent向け」

### The components of agent memory（Anthropic、2026-12-09追加）

- URL: https://www.anthropic.com/research/components-of-agent-memory
- 種別: 技術ブログ（英語、Anthropic Engineering）
- 学べること: セッションをまたぐエージェント長期記憶の構成要素。重みの微調整やセッション内圧縮と区別した上での記憶の定義、Transcripts／Notes／Representations／Injected Context の層構造、「全量記録より選択的記憶が勝る」ことの CL-Bench と Pokémon の実験、オフラインで記憶を整合する Dreaming の仕組み
- 読む価値・目的: 上の DeepLearning.AI コースで扱う「エージェントのメモリ」を、Anthropic側の実装と考え方で深掘りする
- 優先度: **中**
- 備考: 投稿内分類は「AI Agent向け」

### Scaling Managed Agents: Decoupling the brain from the hands（Anthropic、2026-12-09追加）

- URL: https://www.anthropic.com/research/managed-agents
- 種別: 技術ブログ（英語、Anthropic Engineering、2026-04-08公開）
- 学べること: マネージド型エージェント基盤のアーキテクチャ。「脳（モデルの推論と編成）」と「手（サンドボックスやツールなどの実行環境）」と「セッション（イベントログ）」を安定したインターフェースで分離する設計、コンテナを pet ではなく cattle として扱う考え方、認証情報をサンドボックスに渡さないセキュリティ境界、Session ≠ Context Window という原則、分離による TTFT の改善（p50で約60%、p95で90%超の削減）
- 読む価値・目的: Agent Infra の設計原則そのもの。Kubernetes的な「宣言と分離、使い捨て可能な実行環境」の発想と通じる
- 優先度: **高**
- 備考: 投稿内分類は「Agent Infra向け」。ページ上のタイトルは「Scaling Managed Agents with stable interfaces」

### How we contain Claude across products（Anthropic、2026-12-09追加）

- URL: https://www.anthropic.com/research/how-we-contain-claude
- 種別: 技術ブログ（英語、Anthropic Engineering、2026-05-25公開）
- 学べること: 本番エージェントの安全な封じ込め（containment）。リスクは「失敗の起きやすさ × 被害範囲（blast radius）」で捉え、行動の監視ではなく「できること」自体を環境で制限する方針。3製品（claude.ai、Claude Code、Claude Cowork）での隔離方式の使い分け（一時コンテナ＝gVisor、OSレベルサンドボックス＝Seatbelt／bubblewrap、フルVM）、認証情報をサンドボックス内に入れない原則、ネットワーク出站の制御（egress control）、実際に起きた脱出や事故の教訓
- 読む価値・目的: Agent Infra のセキュリティ設計の教科書級のまとめ。強いモデルほど暗黙の制限を迂回するのが上手い、という指摘は運用側の前提として重要
- 優先度: **高**
- 備考: 投稿内分類は「Agent Infra向け」。**URL注意**: 投稿のリンク展開先 `https://www.anthropic.com/research/how-we-contain-claude-across-products` は2026-12-09確認時点で404でした。記事自体は現行URL（この項目のURL）で公開されていることを公式検索結果から確認し、そちらで収録しています

### Effective harnesses for long-running agents（Anthropic、2026-12-09追加）

- URL: https://www.anthropic.com/research/effective-harnesses-for-long-running-agents
- 種別: 技術ブログ（英語、Anthropic Engineering、2025-11-26公開）
- 学べること: 複数のコンテキストウィンドウにまたがる長時間エージェントのハーネス設計。Initializer agent が初期環境（init.sh、JSONの機能リスト、進捗ファイル claude-progress.txt、Git履歴）を用意し、Coding agent が1機能ずつ増分に進めてクリーンな状態で引き継ぐ2役構成。Compaction だけでは足りない理由、早すぎる「完了」宣言への対策、ブラウザ自動化による end-to-end テストの組み込み
- 読む価値・目的: 上の DeepLearning.AI の Agent Harness Engineering コースの実践編にあたる記事。ハーネス設計を本番の失敗パターンから学べる
- 優先度: **高**
- 備考: 投稿内分類は「Agent Infra向け」

### Code execution with MCP: Building more efficient agents（Anthropic、2026-12-09追加）

- URL: https://www.anthropic.com/research/code-execution-with-mcp
- 種別: 技術ブログ（英語、Anthropic Engineering、2025-11-04公開）
- 学べること: MCPツールを直接呼び出しではなくコードAPIとして提示し、サンドボックス内のコード実行で必要なツールだけをその都度読み込む方式。ツール定義と中間結果がコンテキストを圧迫する2つの問題への対処で、トークン使用量を150,000→2,000（98.7%削減）とした例。段階的開示（progressive disclosure）、実行環境内でのデータ絞り込み、PIIのトークン化によるプライバシー保護、状態の永続化と Skills への発展
- 読む価値・目的: エージェントのトークンコスト（FinOps）を基盤側の工夫で下げる具体策。MCPの使い方の標準パターンとして押さえる
- 優先度: **中**
- 備考: 投稿内分類は「Agent Infra向け」

### Demystifying evals for AI agents（Anthropic、2026-12-09追加）

- URL: https://www.anthropic.com/research/demystifying-evals-for-ai-agents
- 種別: 技術ブログ（英語、Anthropic Engineering）
- 学べること: 非決定的なエージェント向け評価（eval）の体系。タスク／トライアル／グレーダー／トランスクリプト／アウトカム／評価ハーネスといった用語の定義、コードベース・モデルベース・人手の3種のグレーダーの使い分け、Capability eval（できることの測定）と Regression eval（劣化の検知）の区別、コーディング／会話／リサーチ／コンピュータ使用エージェント別の評価手法
- 読む価値・目的: エージェントをプラットフォーム化する前提となる「再現可能で自動化された評価基盤」の作り方。運用側の回帰テスト基盤の考え方と通じる
- 優先度: **中**
- 備考: 投稿内分類は「Agent Infra向け」

### /last30days（mvanhorn/last30days-skill、日本語README、2026-12-10追加）

- URL: https://github.com/mvanhorn/last30days-skill/blob/main/README.ja.md
- 種別: GitHubリポジトリ（日本語README、Agent Skill、現行はv4パイプライン）
- 学べること: 「エージェント型ソーシャル検索」のスキル実装。直近30日を対象に Reddit、X、YouTube、TikTok、Hacker News、Polymarket、GitHub、arXiv などを並行検索し、編集者の選別ではなくアップボート・いいね・再生数・実際に動いたお金（予測市場のオッズ）でスコア付けして、エージェントが判定役となって1本のブリーフにまとめる。Claude Code はマーケットプレイス経由、Codex／Cursor／Copilot／Gemini CLI など50以上の Agent Skills ホストには `npx skills add` で導入でき、Reddit・HN・Polymarket・GitHub は設定なしで使える。実行時の正式仕様は `skills/last30days/SKILL.md` 側にある
- 読む価値・目的: 上の Anthropic 記事群が「設計論」なのに対し、こちらは実際に配布されているスキルの実物。SKILL.md という形でエージェントに手順と判断基準を渡す設計（ハーネスの一部品）の具体例として読める。打ち合わせ前の人物・企業調査や、技術トピックの直近動向把握という実用面もある
- 優先度: **中**
- 備考: ユーザーが2026-12-10に日本語READMEのURLで直接指定。英語版は同リポジトリの README.md

---

## メンテナンスメモ

- リンク切れを見つけたら、このファイルの該当項目に「確認日と状態」を追記してから差し替える
- 新しいリンクを追加するときは、カテゴリ・学べること・読む価値／目的・優先度・URL確認日をセットで書く
