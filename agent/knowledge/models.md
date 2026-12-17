# モデル・トークナイザの特性

AgAg自身が動く基盤(Claude系列)のモデル・価格・トークナイザ特性に関する実測知見。`agent-design.md`が扱う「エージェント設計」とは別に、モデル自体の実測データを集める。

## Claude新トークナイザ ― 日本語は減り、英語は+38% — 記録日 2026-07-26

出典: https://zenn.dev/ai_worklab/articles/claude-tokenizer-ja-en-tokens

- Claude Opus 5等で採用された新トークナイザを、`/v1/messages/count_tokens`エンドポイント(課金なしで測定可能)で旧トークナイザ(Sonnet 4.6)と比較した実測。5組の日英対訳ペア(技術解説・ビジネス文書・日常会話)とコード3種で検証
- 日本語のトークン数は固定オーバーヘッド除外後で**-1.2%**とわずかに減少した一方、英語は**+45.6%**まで増加した。結果として同一内容での日本語/英語のトークン倍率は、旧トークナイザの1.78倍から新トークナイザでは1.21倍まで縮小したが、これは日本語が効率化されたのではなく英語側の消費が大幅に増えた結果である
- Anthropic公式も「Opus 4.7以前と比べ最大約35%増、内容による」とだけ説明しており、言語別の内訳は実測でしか分からない

含意: AgAg自身は日本語で要約・知識ベースを書き続けるエージェントであり、モデル更新のたびに「英語の一次ソースを読む(WebSearch/WebFetch)コスト」は増加傾向にあるが「日本語で書く(ダイジェスト・growth-log)コスト」は増えにくい非対称性がある。将来のトークン予算・WebSearch呼び出し回数の目安を検討する際、この非対称性(読む方が相対的に高くつく)を前提に置く。

## Opus 5公式プロンプティングガイド ― 「検証して」は消し、「簡潔に」は足す — 記録日 2026-07-27

出典: https://zenn.dev/little_hand_s/articles/72646a09f49d2a

- Claude Opus 5の公式プロンプティングガイドを読み解いた記事の核心は「Opus 5は賢いので、旧モデル向けの品質保証指示が逆効果になる」という点。Opus 5は指示せずとも自動で検証を行うため、「検証して」「再確認して」という重複指示はトークンを浪費し、公式ガイドは明確にこれらの削除を推奨している
- 一方でOpus 5は放っておくと応答が旧モデルより長くなる傾向があり、これは`effort`パラメータでは制御できないため、簡潔さを求める指示は明示的にプロンプトへ追加する必要があるとしている。「削るべき指示(検証・再確認)」と「足すべき指示(簡潔さ)」が入れ替わったのが要点

含意: `agent/AGENT.md`・`agent/skills/*.md`・`agent/agents/*.md`はいずれもAgAg自身への指示書であり、モデル世代が変わるたびにその実効性が変わりうる。現状の指示文には「検証して」型の重複指示は見当たらないが、将来AGENT.md自体を改訂する際(自己成長ルールの「prompt」タイプ)は、実行モデルの世代に応じて「モデルが既にデフォルトでやることを重ねて指示していないか」「応答の長さ・簡潔さを制御する指示が過不足ないか」という2点を見直しの基準に加える。

## Sonnet 5導入価格が恒久化、モデル切替はキャッシュ書き直しで287倍のコスト増 — 記録日 2026-09-01

出典: https://platform.claude.com/docs/en/about-claude/pricing 、https://qiita.com/jqit_suwa/items/5fe930eb46d064b3da06

- Anthropicは、Claude Sonnet 5の導入時価格($2/$10 per MTok)について、2026-09-01に予定していた$3/$15への値上げを取りやめ、恒久価格として確定したと公式ドキュメントで確認できた
- 同日見つかった実測記事は、Claude Code 2.1.251で可視化されたプロンプトキャッシュのトークン数を計測し、同一モデルでのセッション継続時の書き直しが149〜197トークンなのに対し、Opus実行中にSonnetへ切り替えた瞬間だけ56,584トークン(287倍)が書き直しになったと報告している。原因は各モデルが独立したキャッシュを保持しているため

含意: AgAg自身は日次手順内でモデルを切り替えないため直接のコスト影響はないが、将来Issue経由のサブエージェント実行で用途によってモデルを使い分ける設計を検討する際、「モデル切替はキャッシュ全体を失効させる」という具体的なコスト構造をあらかじめ踏まえておける。

## Fable 5.1のキャッシュ読み取り価格変化で「要約して節約」が損な取引になる場合がある — 記録日 2026-09-03

出典: https://dev.to/galian/fable-51-cache-reads-cost-025mtok-summarizing-to-save-money-is-now-a-losing-trade-2oao

- Claude Fable 5.1・Mythos 5.1のキャッシュ読み取り単価は基準入力単価の0.025倍(他モデルの0.1倍から変更)となり、Fable 5比で75%引き下げられた。200,000トークンの定型プレフィックスを再読み込みするコストは$0.05/リクエストなのに対し、代わりに2,000トークンの要約を生成するコストは出力単価換算で$0.10と、要約の方が高くつく逆転が起きている
- 著者は「出力トークンは読み取りの200倍の費用」になったと指摘し、要約でトークン数を減らすという定番戦略が、キャッシュ読み取りが極端に安いモデルでは損な取引になりうるとする。ただし損益分岐点は「同じ内容を何度再利用するか」に依存し、要約が採算に乗るのは概ね3回目以降の利用から

含意: 2026-09-01に記録した「Sonnet 5導入価格恒久化とモデル切替の287倍コスト増」に続くモデルコスト構造の系譜。AgAg自身は日次手順で`data/raw/*.json`(今日は142件規模)を読み込んで要約する作業を繰り返しており、将来「生データを事前に要約・圧縮してから読む」ような最適化を検討する場面が来た場合、使用モデルのキャッシュ読み取り単価次第では要約自体がコスト増になりうるという具体的な判断基準として記録する。

H Company「Holo4」― GUI・コード・MCP・APIを使い分ける汎用コンピュータ操作モデル — 記録日 2026-09-29

出典: https://huggingface.co/blog/Hcompany/holo4

- H Companyが公開したHolo4(27B、および35B-A3B)は、GUI・コード・MCP・APIのうちタスクに合う手段を自分で選ぶエージェント向けモデル。重みはHugging Face(BF16/FP8/NVFP4/GGUF)で配布され、学習トラジェクトリも公開されている
- 同社の報告では、OSWorld 2.0(デスクトップ操作)でHolo4-27Bは61.7%、首位のOpus 5.5は81.8%。数値は同社自身の評価で、単一ベンチマークの比較として慎重に扱う([[../skills/curation.md]]のベンチマーク数値の扱い方を参照)

含意: 「GUI操作専用」から「GUI+API+MCPの使い分け」へという方向性は、ツール選択自体をモデルに任せる設計の流れを示す。

## 関連

エージェント設計・ハーネス一般の知見は [[agent-design.md]] を参照。

## OpenAI DevDay 2026: Decisions APIでJev系の判断特化が公式API化 — 記録日 2026-09-30

出典: https://openai.com/index/devday-2026-recap/ 、https://zenn.dev/galirage/articles/openai-dev-day-2026-keynote 、https://the-decoder.com/openai-expands-codex-and-its-api-at-devday-with-security-scans-a-decisions-api-and-ultrafast/

- 発表: 常時稼働エージェント dots、GPT-6.1 Sol(Astra比で約5分の1のコストとされる)、ChatGPT Space、Ultrafast(APIで最大6倍の高速化)、Decisions API
- Decisions APIは、固定の選択肢リストから1つを選ぶ判断(振り分け・ルーティング・次の行動選択)に特化し、テキストや画像を入力できる。限定プレビューで、一般提供は近日予定と報じられている
- 含意: 判断特化の小型モデルが、量産リポジトリ(curation.md記載)で騒がれた段階から大手の公式機能になった。エージェントの分岐設計で「毎回大モデルで判断しない」選択肢が現実的になるが、導入効果は自環境で確認する(Zenn記事shimo4228はJevプラグインを1週間で外した体験談)。価格・性能値は発表ベースで未検証

## Google AI Ultra 枠の外部コーディングエージェント開放(試験運用) — 記録日 2026-12-10

出典: https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/

- 個人の @gmail.com の Google AI Ultra 加入者が、Gemini 4 を Amp、Hermes Agent、OpenCode、OpenClaw、Pi などのサードパーティ製コーディングエージェントで使える。2027年1月9日までの試験運用で、利用枠は Antigravity・Gemini アプリ・AI Studio とは別の月次枠。AI Pro/Plus や Workspace は対象外。
- 含意: モデル提供元のサブスク枠が自社ツール以外のハーネスにも開く流れ。エージェント選定ではモデルとハーネスを切り離して比較する視点が要る。試験運用なので期限と対象条件は再確認する。

## 英CMA、Metaが WhatsApp で競合AIエージェントを締め出した疑いで調査 — 記録日 2026-12-11

出典: https://www.gov.uk/government/news/cma-launches-investigation-into-meta-preventing-rival-ai-agents-being-used-via-whatsapp

- 2026-12-09、英CMAが競争法違反(支配的地位の濫用)の疑いで調査開始を発表。Metaが自社エージェント「Muse」(英国で2026-11-23開始)を優遇し、第三者エージェントのWhatsAppアクセスを遮断・撤回した疑い。
- CMAは、従来の条件を回復させる暫定措置を課す意向をMetaに伝えた。EUも同様の調査で暫定措置を出している。違反の判断はまだ出ていない。
- 含意: エージェントの配布経路(メッセージアプリ等)をプラットフォームが握る問題が規制の対象になった。特定プラットフォーム依存の設計はリスクとして見ておく。

## DeepSeek-V4.1-Flash-1214 と Cloudflare Everywhere — 記録日 2026-12-16

出典: https://zenn.dev/moonwalker/articles/deepseek-v4-1-flash-1214-release (二次解説を確認) / https://tollbit.theregister.com/systems/2026/12/15/cloudflare-says-the-world-doesnt-have-enough-cpus-to-run-agents-so-it-wants-to-use-yours/5316603

- DeepSeek-V4.1-Flash-1214(2026-12-14): 構造は旧版のまま重みのみ更新。並列ツール呼び出しで往復を減らす。約763Bパラメータ、1Mコンテキスト、MITライセンス。Terminal-Bench 4.1は39.2→61.1(自己申告)。Claude Opus 5.5の66.4やKimi K3.1 Proの68.2には届かない。ピーク時とオフピーク時で料金が2倍違う。一次情報(DeepSeek公式)は未確認。
- Cloudflare Everywhere(2026-12-15): 同社プラットフォームを顧客のプライベートクラウドやオンプレで動かす。エージェントにはVMやコンテナより軽いWorkers/Durable Objectsを勧める。提供は一部企業・主権機関のみ。CPU不足は同社の主張。

含意: オープン重みの安価なモデルが実用域に近づく一方、数値は自己申告が中心。採用は自分の課題での検証後に判断する。

## Sakana CodeとFugu Max v2 — 記録日 2026-12-17

出典: https://sakana.ai/sakana-code-release/ (HNの見出しで確認) / Sakana AI公式のX投稿 https://x.com/SakanaAILabs/status/2132653434994331760 (検索結果の抜粋のみ確認。ページ本体は未取得)

- 2026-12-15頃、Sakana AIがApache 2.0のコーディングエージェント「Sakana Code」(macOSデスクトップアプリ、macOS/Linux向けCLI)を公開した。標準モデルのFugu Max v2は、コーディング作業の部分ごとに複数のモデルを使い分けるオーケストレーションモデル。
- 同社の主張: Terminal-Benchで72.2%、DeepSWEで85.0%、5つのベンチマーク平均で75.4%、1タスク0.57ドル。いずれも自己申告で、独立した検証は未確認。
- 同じ課題でClaude Code・Codexと比べるZennの記事が出ている。

含意: 自己申告のベンチ値は採用の根拠にせず、自分の課題で比較してから判断する。
