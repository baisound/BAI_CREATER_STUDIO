# 制作画面への未統合ソース・機能と移植候補（2026-11-29）

基点は Studio の `main 98d57d7`（PR #337）。対象は現行 `studio/v05/`、旧画面 `/`・`/camera.html`、中間画面 `/workspace/NN`、ローカルにある旧版チェックアウト・未マージブランチ・既存の移植元と関連ツール。画面上の入口に加え、同じ作品の時刻での評価、保存・復元、出力への接続を確認した。判定は静的照合と既存の代表検証記録による。依頼と進捗は [Issue #338](https://github.com/baisound/BAI_CREATER_STUDIO/issues/338)。

## ロードマップに入れる順序

優先度は **制作中の手戻りを減らすか、動く処理を再利用できるか、既存の作品時計・保存・出力へ小さく接続できるか** で判断した。順4から続け、各項目を該当段階に置く。順1〜3の残件も元の要件で追う。

| 順 | 優先する作業 | 既存要件・最初に流用するもの | 最小の受け入れ条件 |
|---|---|---|---|
| **4** | **口形候補の自然さと局所修正** | LIP-001/003/007/009。既存のかな・閉口候補、口形区間編集、表情キー、合成VMD経路 | 確定かなの1フレーズで、ま行・ぱ行・ば行、促音、撥音、長音のある候補と修正前後を確認できる。口と表情を合わせた状態が再読込、VMD、動画で同じ時刻に再現される。手修正は候補の再生成時に保護する |
| **5** | **接地補正を別名VMDとして使う** | MOTION-010/011/012、REVIEW-002。現行の接地補正・足裏計測・VMD候補の検査と採用 | 1体・片足・2秒以内で補正前後の足裏高さと横滑りを比較。保存した補正を既存VMD候補として出し、再読込・採用・元に戻すまで確認。試験では元VMDのハッシュと補正区間外の姿勢を比較する |
| **5の後半** | **原動作・適用先・重ね合わせの同期比較** | REVIEW-001/002/003/004、MOTION-014。中間画面の2体比較、別ビューアーの同フレーム比較と計測 | 1組で作品時刻のシークを共有。原動作が利用できない場合は補正前を比較元として表示し、由来を区別。最大誤差のフレームに移動し、モデル・動作・時刻・物理条件付きで結果を保存できる |
| **6** | **曲線レールを制作中のカメラに接続** | CAM-003/008/009/015。旧 `camera_rig.js` の制御点・等速サンプルとキー生成、現行のカメラ行と評価器 | 曲線レール1本を編集し、候補を同じ作品のカメラ行へ保存。再読込・シーク・MP4で始点・中点・終点とカット境界を照合。クレーン、追従、VMD往復、自動構図の残件はそれぞれの要件へ接続する |
| **7 前半** | **SRTを表示用字幕として編集・動画へ出す** | LYRIC-002/004、LIP-001の入力処理。既存SRT解析、v0.5の配置保存、字幕の時刻補正は姉妹ツールの契約を参照 | 2字幕の重なり・空白を保って配置し、本文・開始/終了・位置・フォントを編集。保存復元、選択フレームの見え方、動画出力が一致する。元SRTと採用済み口形は保持する |
| **7 後半** | **JIZURAの行/LRCと最小演出を接続** | LYRIC-001/003/004。固定版のパーサーと最小2D演出を限定利用 | 上流fixtureと行、LRC、スラッシュ区切り、最小演出の結果を照合。Studioの作品時計と字幕描画を共用し、版・帰属・依存とフォント代替を記録する |

## ソースと機能の棚卸し

「限定接続」はv0.5で一部が通る状態。「旧画面のみ」は調べた入口が旧系にある状態。「別実装」は移植元コードを確認した状態。「設計」は仕様またはモックを確認した状態。いずれも全条件の動作を示すものではない。

| 領域 | 移植元・再利用するソース | v0.5との照合と判断 |
|---|---|---|
| PMXの口形生成・子音 | [`lip_candidates.py`](../../bai_studio/v05/lip/lip_candidates.py)、[`lip_drafts.py`](../../bai_studio/v05/lip/lip_drafts.py)、[`srt-source-ui-v187.js`](../../studio/v05/js/srt-source-ui-v187.js) | **限定接続。** 等分したモーラ、促音・撥音の閉口、長音の母音継続、唇を閉じる子音の候補が存在。残るのは実フレーズに沿う境界・長さの改善、手直しと採用の確認。順4 |
| 歌声に合わせた音素時刻 | [A1実装設計](../specs/A1_LIP_IMPLEMENTATION_DESIGN_JA.md) の LIP-002 | **設計。** SRTの時刻から配分する候補と、歌声から推定する音素境界は別工程。任意の歌声アラインメントは音源・辞書・精度を揃えて評価する後続 |
| 表情、視線、瞬き | [`pmx-face-timeline-v98.js`](../../studio/v05/js/pmx-face-timeline-v98.js)、[`lip_vmd_composite.py`](../../bai_studio/v05/lip/lip_vmd_composite.py) | **限定接続。** PMXキーの保存・表示と口形合成の入口がある。順4で口と同じ作品で代表評価し、汎用の視線・瞬きは LIP-009 の残件へ |
| 複数人ダンスと隊形 | [`multi_motion.py`](../../bai_studio/v05/motion/multi_motion.py)、[`multi-model-motion-v59.js`](../../studio/v05/js/multi-model-motion-v59.js)、[B1設計](../specs/B1_MULTI_DANCER_IMPLEMENTATION_DESIGN_JA.md) | **限定接続／設計。** 個体ごとの配置・動作と、フォーメーション変更・カノン・衝突回避・個別VMD一括出力を区別。DANCE-001〜007の後続 |
| GLBからVMD、骨の手修正 | [`glb_vmd.py`](../../bai_studio/v05/motion/glb_vmd.py)、[`pmx-fk-timeline-v106.js`](../../studio/v05/js/pmx-fk-timeline-v106.js)、[`pose_ik_ui.js`](../../pose_ik_ui.js) | **限定接続／旧画面。** 変換と限定FK/IKは既存。変換先・骨格・区間を増やすときも現在のマップ、差分層、検査を利用。MOTION-010/011、順5 |
| PMX接地とVMD採用 | [`target-contact-fit.mjs`](../../studio/v05/js/target-contact-fit.mjs)、[`multi-model-ui-v58.js`](../../studio/v05/js/multi-model-ui-v58.js)、[`vmd_adoption.py`](../../bai_studio/v05/motion/vmd_adoption.py) | **限定接続。** 区間補正の比較・差分保存とMP4への反映は代表検証済み。接地差分を独立したVMDにして検査・採用する経路の明示と代表試験を順5へ |
| 3面比較とフレーム証跡 | 新春動作ビューアー `viewer.mjs` の source/target/overlay・キャプチャ、Studio [`retarget-view.js`](../../studio/js/features/retarget-view.js) の2体比較 | **別実装／中間画面。** 同一時刻の重ね合わせと比較結果の証跡化を順5後半へ。各ビューアー固有のサーバーやMCPを増設する必要はない |
| スキン頂点の接地・干渉 | ビューアー `runtime/mesh-qa.mjs` の `soleMarkers`・`evaluatedSoles`・`poseMetrics`、`runtime/audit-all.mjs` | **別実装／重複あり。** PMX側の実足裏測定は接続済み。VRM/FBXの比較指標への応用を優先。衣装干渉の近似値はその計測範囲を表示し、全面の衝突判定は REVIEW-002/012 の後続へ |
| VRM/FBX転写・連結と骨格差 | ビューアー `runtime/target-vrm.mjs`・`motion-core.mjs`・`source-profiles.mjs`・`chain-motion.mjs`、Studio [`vrm_local_transfer.py`](../../bai_studio/retarget/vrm_local_transfer.py) | **別実装／重複あり。** 既存Studioの転写・連結を使い、VRMアダプターと実データで再現した骨格差だけを持ち込む。REVIEW-006/011、MOTION-005/019 |
| VRMの揺れ比較 | ビューアー `viewer.mjs` の SpringBone リセット、物理ON/OFF・プリロール、Studio [`timeline-pmx-physics.mjs`](../../studio/v05/js/timeline-pmx-physics.mjs) | **別実装。** 既存PMX物理は接続済み。VRMで同一フレームの物理比較を REVIEW-009 の後続へ。プレーヤーと書き出しの時計を揃える |
| 扇の把持・開閉 | ビューアー `runtime/fan-grip-calibration.mjs`・`fan-phase-chain.mjs`・`fan-motion.mjs` | **別実装。** 掌向きの比較機能を汎用化できる余地はある。専用扇・動作は対応モデルと素材条件を確認してから REVIEW-006/007 と DANCE-009 へ |
| 旧カメラの曲線レール・クレーン・周回・親子 | [`camera_rig.js`](../../camera_rig.js)、[`camera.js`](../../camera.js)、[`test_camera_rig.js`](../../test_camera_rig.js) | **旧画面のみ。** 曲線評価とキー生成を順6で優先。別の再生時計・保存を持つ旧画面の一括移植はコストが高い |
| カメラVMDと手付けキー | [`camera_vmd_local.js`](../../camera_vmd_local.js)、[`vmd_codec.py`](../../bai_studio/camera/vmd_codec.py)、[`vmd_bridge.py`](../../bai_studio/camera/vmd_bridge.py)、[`camera-sync-v29.js`](../../studio/v05/js/camera-sync-v29.js) | **限定接続／旧画面。** 旧VMDの補間・読込・再出力と、v0.5内での編集・同じ行への保存・再出力を分けて照合。CAM-001/003/015/016、順6 |
| 自動全身構図、追従、DOF | ビューアー `runtime/conservative-world-bounds.mjs`・`check-frustum.mjs`、Studio [`camera_framing.js`](../../camera_framing.js)・[`focus-render-consistency-v50.js`](../../studio/v05/js/focus-render-consistency-v50.js)・[`camera_dof.js`](../../camera_dof.js) | **別実装／限定接続。** ピント診断や保存構図が既存。動く被写体の見切れを検出する範囲計算を候補にし、DOFの描画品質・複数人追従と分ける。CAM-004/005/011/017、REVIEW-008、順6 |
| 大型ステージ、照明・カメラ往復 | [PMX撮影コピーの代表検証](../v05/CINEMAOPERATOR_ANIMATED_SCENE_20261114_JA.md)、[B3ステージ仕様](../specs/B3_LYRICS_STAGE_IMPLEMENTATION_DESIGN_JA.md) | **限定接続／設計。** Blenderカメラ取込・CinemaOperator BakeとPMX撮影コピーは代表接続済み。照明・大型ステージ・可動ギミック・PMX部分出力・骨編集往復は順6と既存要件へ |
| SRT字幕と字幕の再配置 | Studio [`srt_sources.py`](../../bai_studio/v05/lip/srt_sources.py)、BAI VIDEO PRODUCTION `subtitle_edit_remap.py`・`resolve_subtitle_handoff.py` | **限定接続／別実装。** StudioのSRTは口形用に通る。字幕を画面へ描き出す最初の単位は順7前半。カット変更に伴う字幕の再配置は外部の処理契約と試験を再利用候補とする |
| 歌詞・文字アニメーション | JIZURA 0.10.1 の [`08_planner.js`](https://github.com/852wa/JIZURA/blob/fc16bfe43ea4a6c25a21f1caf04d17326de14f00/src/08_planner.js)・[`05_anim.js`](https://github.com/852wa/JIZURA/blob/fc16bfe43ea4a6c25a21f1caf04d17326de14f00/src/05_anim.js)、[B3設計](../specs/B3_LYRICS_STAGE_IMPLEMENTATION_DESIGN_JA.md) | **別実装／設計。** 行/LRCと最小2D演出から。上流コードの `J` 依存とフォント・演出素材の権利を個別確認。3D文字・全パック・ランダム演出の網羅は後続。 [固定版のMITライセンス](https://github.com/852wa/JIZURA/blob/fc16bfe43ea4a6c25a21f1caf04d17326de14f00/LICENSE) |
| BPM・拍・イベント同期 | [`timeline-v04.js`](../../studio/v05/js/timeline-v04.js)、[歌詞・ステージ仕様](../specs/LYRICS_STAGE_SPEC_JA.md) | **設計／制作時計は既存。** 音声サンプル位置から、字幕・振付・カメラが共通参照できる拍マーカーを LYRIC-006 に保持。初期字幕の必須条件からは外す |
| FXとMME | [`timeline_effects.py`](../../bai_studio/v05/timeline/timeline_effects.py)、[A3設計](../specs/A3_MMD_EFFECTS_IMPLEMENTATION_DESIGN_JA.md) | **限定接続／設計。** 作品での範囲・値・プレビューの一部を保持し、Ray-MMD/MME素材互換・複雑な描画・MMDへの出力は RENDER-011〜015 の後続 |
| EXR、書き出し途中からの復旧 | [`png_sequence.py`](../../bai_studio/v05/render/png_sequence.py)、[`sequence_checkpoint.py`](../../bai_studio/v05/render/sequence_checkpoint.py)、[`frame_video.py`](../../bai_studio/v05/render/frame_video.py) | **限定接続。** RGBA PNG＋WAV、PNG再開、H.264復旧は代表接続済み。EXR・他codec復旧・未保持旧ジョブ等は順3の残件 |
| NLEへ編集状態を渡す | BAI VIDEO PRODUCTION `premiere_fcp7_xml.py` の `compile_premiere_fcp7_xml` と `tests/test_task025_premiere_fcp7_xml.py`、BAI Local ImageのPREVIZ受渡し文書 | **別実装あり／候補。** 順7以降にStudioの映像・音声・字幕・時間範囲を外部編集へ渡す候補。XMLの構文確認とResolve等への実取込は別ゲート。3Dの中身は完成映像または連番で渡す |
| 音声キュー、SE検索・試聴 | bai-voice-log `docs/WORKFLOW.md`・`bai_voice_log/mix.py`、BAI SFX Engine `src/bai_sfx/bridge.py`・`catalog.py` | **別実装あり／候補。** 既存ミキサー・VST処理を使い、採用済み音声、SRT、キューとSE参照の受渡しを評価。外部の鍵・履歴・音源・検索DBを公開版に含めない |
| 旧作品と素材の全面移行 | [移行マニフェスト](../integration/MIGRATION_MANIFEST.json)、[旧状態の設計](V05_REBUILT_ROADMAP_20261102_JA.md)、[`user_assets.json`](../../data/integrated_v02/user_assets.json) | **限定接続。** 添付由来の台帳と代表形式は接続済み。既存IDの同一性、旧作品全体と例外形式は DATA-001/008/016 等へ。素材の重複コピーは避ける |

## コードの出どころと取り込み方

- **旧版・ブランチ。** v33 `04e0f44` と v61 `75f39a4` のコミットは基点の祖先。旧フォルダーの一括取り込み候補から外した。6本のローカル枝をパッチ単位で照合。 `codex/issue63-workflow` の `d90c0ca` と `e7637ae` に中間UIのカメラ導線と読み取り専用の制作文脈が残る。v0.5の共有シーン・カメラ行が既にあるため、テスト観点を参照する。残りの差は設計・作業記録または適用済みパッチだった。旧フォルダーの未コミット内容や他PCのブランチは未照合。
- **新春動作ビューアー。** `20261015_v02` の展開ソースを照合。隣接ZIP内でも主要6ファイルのバイト一致を確認した。SHA-256の先頭12桁は `viewer.mjs` 722d1959304f、`mesh-qa.mjs` a7727c9884dd、`target-vrm.mjs` 4d3fed5721d2、`conservative-world-bounds.mjs` 2a8527e1f34a、`fan-grip-calibration.mjs` 24d6bec7766f、`fan-phase-chain.mjs` 82974de2e102。配布権とStudio側のThree/VRM API・単位・時刻の互換は実装時に確認する。プロジェクト固有モデル・実行環境・大容量証跡は元保管先を参照する。 [元の監査](ATTACHMENT_20261015_V02_ANALYSIS_JA.md)
- **姉妹ツール。** BAI VIDEO PRODUCTION `5bc090b`、BAI Local Image `64be2e5`、bai-voice-log `6b58bcc`、BAI SFX Engineのローカル配置を照合。BVP本体は確認した版のLICENSEがMIT。SFX Engine本体は確認したローカル版では独自ライセンスで、bai-voice-logは非公開。Studioは公開リポジトリのため、非公開実装の複製より、ローカルでのファイル受渡しと小さな変換を優先候補とする。
- **保留範囲。** 旧バックアップZIP全内容、他PC、未取得の外部案件、フォントやすべての第三者素材の権利、VMD Sizing等の周辺ツール全体は未照合。今回の候補は確認できた制作経路とソースに基づく。文書更新のため、ブラウザ、実素材、GPU、NLE、両MCPの新規機能試験は未実施。

実装時は既存のプロジェクトID・素材ID・作品FPS・revisionを使い、手動UIと両MCPを共通処理に接続する。各単位で異常入力、非破壊保存、再読込、同じフレームの出力、Windows/Linuxの対応範囲を検証する。完成度は元の機能台帳で管理する。
