# 付録: 概念マップ {#vi}

用語やタスクを選ぶと、本の中でそれを扱う節へ移動します。

!!! map-legend ""
    - **アーキテクチャ**{.cat-arch}
    - **学習**{.cat-train}
    - **プロンプトエンジニアリング**{.cat-prompt}
    - **生成**{.cat-gen}
    - **品質と安全性**{.cat-quality}
    - **RAG とデータ**{.cat-rag}
    - **最新のモデルの機能**{.cat-modern}
    - **運用の実践**{.cat-prod}

!!! concept-group cat-arch "モデルのアーキテクチャ"
    - [1. Transformer（トランスフォーマー）](#1-transformer)
    - [2. トークン / サブワード](#2-token-subword)
    - [3. トークナイザー](#3-tokenizer-tokenization)
    - [4. BPE](#4-bpe-byte-pair-encoding)
    - [5. BOS / EOS / PAD](#5-bos-eos-pad-tokens)
    - [6. 埋め込み](#6-embedding)
    - [7. 位置エンコーディング](#7-positional-encoding)
    - [8. アテンション](#8-attention-self-attention)
    - [9. マルチヘッドアテンション](#9-multi-head-attention)
    - [10. KV キャッシュ](#10-kv-cache)
    - [11. コンテキストウィンドウ](#11-context-window)
    - [12. パープレキシティ](#12-perplexity)
    - [ロジット / ソフトマックス](#logits)

!!! concept-group cat-gen "生成と推論"
    - [13. 推論](#13-inference)
    - [14. プリフィル / デコード](#14-prefill-decode-phases)
    - [15. レイテンシ / TTFT](#15-latency-ttft-time-to-first-token)
    - [16. スループット](#16-throughput-tokenssec)
    - [17. バッチ / 連続バッチ処理](#17-batch-size-continuous-batching)
    - [18. 投機的デコーディング](#18-speculative-decoding)
    - [19. ビームサーチ](#19-beam-search)
    - [20. トークンの確率](#20-token-probability-log-probability)
    - [サンプリング](#sampling)

!!! concept-group cat-train "学習と適応"
    - [事前学習と損失関数](#pretraining-next-token)
    - [21. 指示チューニング](#21-instruction-tuning-instruction-following)
    - [22. RLHF / DPO / PPO](#22-rlhf-dpo-ppo)
    - [23. ファインチューニング / LoRA](#23-fine-tuning-lora-qlora)
    - [24. 量子化](#24-quantization-gguf-gptq-awq-exl2)
    - [25. 蒸留](#25-distillation)
    - [26. MoE](#26-mixture-of-experts-moe)
    - [27. 破滅的忘却](#27-catastrophic-forgetting)
    - [28. 過学習 / 学習不足](#28-overfitting-underfitting)
    - [29. ベンチマーク](#29-benchmark-mmlu-humaneval-gsm8k)
    - [29a. 学習データ](#29a-training-data)

!!! concept-group cat-prompt "実践プロンプトエンジニアリング"
    - [タスクの定義と受け入れ条件](#task-acceptance)
    - [メッセージのロールと信頼の境界](#messages-trust)
    - [30. プロンプトテンプレート](#30-prompt-template-chat-template)
    - [31. システムプロンプト](#31-system-prompt)
    - [32. Few-Shot / Zero-Shot](#32-few-shot-zero-shot-one-shot)
    - [33. インコンテキスト学習](#33-in-context-learning-icl)
    - [34. Chain-of-Thought](#34-chain-of-thought-cot)
    - [34a. プロンプトの技法](#34a-advanced-prompting)
    - [35. マルチターン](#35-multi-turn-single-turn)
    - [35a. 会話のコンテキストの管理](#35a-context-management)
    - [36. トークン / レート制限](#36-token-limit-rate-limit)
    - [37. プロンプトキャッシュ](#37-prompt-caching)

!!! concept-group cat-quality "品質と安全性"
    - [38. ハルシネーション](#38-hallucination)
    - [39. グラウンディング](#39-grounding)
    - [42. 構造化出力](#42-structured-output)
    - [冪等なツール呼び出し](#tool-idempotency)
    - [43. ツールの使用](#43-tool-use-function-calling)
    - [44. エージェント的なワークフロー](#44-agentic-workflow)
    - [45. スキャフォールド](#45-scaffold-orchestration)
    - [46. アライメント](#46-alignment)
    - [47. ガードレール](#47-guardrails)
    - [48. 安全フィルター](#48-safety-filter-content-moderation)
    - [49. プロンプトインジェクション](#49-prompt-injection)
    - [50. ジェイルブレイク](#50-jailbreak)
    - [50a. プライバシーとデータ漏えい](#50a-data-privacy)

!!! concept-group cat-rag "RAG とデータ"
    - [RAG の答えを診断し、引用を確かめる](#rag-evidence)
    - [40. RAG](#40-rag-retrieval-augmented-generation)
    - [41. チャンク分割](#41-chunking)
    - [41a. 検索のための埋め込み](#41a-embedding-models-vector-db)
    - [41b. リランキングとハイブリッド検索](#41b-reranking)
    - [文書のバージョンとアクセス権](#rag-document-lifecycle)
    - [コンテキストウィンドウ](#11-context-window)
    - [54. Lost in the Middle](#54-lost-in-middle)

!!! concept-group cat-modern "最新のモデルの機能"
    - [51. 推論モデル](#51-reasoning-models)
    - [52. マルチモーダル](#52-multimodal)
    - [60. MCP](#60-mcp)

!!! concept-group cat-prod "運用の実践"
    - [評価そのものを確かめる](#eval-verifier-quality)
    - [プロンプトの対応のある比較](#eval-paired-holdout)
    - [キャリブレーションと人によるレビュー](#calibration-abstention)
    - [オブザーバビリティとトレース](#observability-trace)
    - [53. 評価](#53-evals)
    - [55. プロンプトチェーン](#55-prompt-chaining)
    - [56. トークンの経済性](#56-token-economics)
    - [57. モデルの選び方](#57-model-selection)
    - [58. プロンプトのバージョン管理](#58-prompt-versioning)
    - [59. エラー処理](#59-error-handling)
    - [シャドーデプロイ、カナリア、ロールバック](#production-rollout)

!!! concept-group cat-prod "エージェントによるソフトウェア開発"
    - [エージェントはリポジトリでどう動くか](#agent-loop)
    - [なかなか消えない失敗を調べる](#agent-debug-hypotheses)
    - [タスクに合った進め方を選ぶ](#agent-methods)
    - [仕様駆動開発](#agent-spec)
    - [最初の編集の前の調査と計画](#agent-research-plan)
    - [トークンとコンテキスト](#agent-context)
    - [スキルをつなぐ](#agent-skills)
    - [スキルの更新をレビューする](#agent-skill-provenance)
    - [エージェントの作業環境: ハーネス](#agent-harness)
    - [手作業のチェックをテストにする](#agent-script-workshop)
    - [エージェントの使い捨てスクリプトから作業環境を育てる](#agent-harness-growth)
    - [API と UI の作業環境](#agent-harness-interfaces)
    - [作業環境によるトークンの節約を測る](#agent-harness-cost)
    - [エージェントのワークフローの2つの版を比べる](#agent-workflow-eval)
    - [AGENTS.md をどこに置き、何を書くか](#agent-repo-instructions)
    - [プロジェクトの構成、仕様書、ログ、レビュー](#agent-project-records)
    - [次の増分をいつ始めるか](#agent-entropy-routine)
    - [使われていないように見えるコードを確かめる](#agent-dead-code)
    - [エージェントの権限の制限](#agent-action-permissions)
    - [外部ツールは誰の ID で動くか](#agent-tool-identity)
    - [2つの検索インターフェースを比べる](#agent-tool-evals)
    - [協力と引き継ぎ](#agent-execution)
    - [Markdown のセッションログ](#agent-work-journal)
    - [ログから作業を再開する](#agent-resume-journal)
    - [複数のセッションにわたって変更を届ける](#agent-multi-session)
    - [中断した操作を立て直す](#agent-recovery)
    - [店舗のオペレーターの目線での受け入れ](#agent-acceptance)
    - [受け入れのチェックそのものを試す](#agent-independent-verification)
    - [コードベースのエントロピーを抑える](#agent-code-entropy)
    - [エージェントどうしで変更をレビューする](#agent-cross-review)
    - [調査をサブエージェントに任せる](#agent-delegate-research)

[本のまとめ](#book-conclusion)の実例に戻りましょう。

---
