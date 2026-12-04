# ゴールデンテストベクター（damage golden vectors）

PokeLabo iOS のダメージ計算の回帰テストに使うテストベクター。計算を変えたときに、意図しない期待値の変化を機械検知する。
もとは Swift / Kotlin / Python / TypeScript の 4 実装の一致を見る共有ベクターだったが、今は iOS（`PokeLabo/Domain`）だけが使う。

- **正本はこのディレクトリ**（`golden/damage/*.json`）。ただし**手編集は禁止**
- ケースの定義・期待値は iOS リポジトリの `tools/golden-gen`（参照実装 = `PokeLabo/Domain`）から生成する
- 期待値は参照実装の出力なので、再生成だけでは正しさの裏付けにならない。iOS リポジトリの `scripts/check_calc.sh` が全ケースを Smogon の `@smogon/calc` で計算して突き合わせる（比べられないケースは理由つきの除外表で管理し、Showdown の式で求めた独立値をケース定義に持たせる）
- **アプリ配信用の `manifest.json` には含めない**（アプリのリモート同期とは無関係）
- **`update.py` はこのディレクトリに触れない**こと（update.py 改修時の注意）

## 運用フロー（新メカニクス追加・仕様変更時）

```
1. iOS (PokeLabo) でメカニクスを実装しユニットテストを通す
2. tools/golden-gen/Sources/GoldenKit/Cases/ にケースを追加
   （新分岐は発動 + 非発動の最低 2 ケース。特性は ability:<nameEn>、道具は item:<nameEn> のタグ必須 —
     resolver との突合せテストが漏れを検出する）
3. PokeLabo をコミットした後、PokeLabo リポジトリで scripts/generate_golden.sh を実行 → ここに diff が出る
   （生成元のコミットが index.json に入る）
4. 期待値の変化が意図どおりかを diff と scripts/check_calc.sh で確かめる
5. pokelabo-data をコミット & push
```

再生成の決定性確認: `PokeLabo/scripts/verify_golden.sh`（2 回生成してケースファイルのバイト一致を検証）

## ファイル構成

```
golden/damage/
├ index.json   {schemaVersion, generator:{sourceCommit, generatedAt}, files:[{name, caseCount}]}
├ basics.json / rounding.json / stats.json / context.json / weather_terrain.json
├ abilities_attacker.json / abilities_defender.json / items.json
├ special_moves.json / multi_hit.json / carried_state.json / mega.json / regressions.json
```

- 各ファイルはケースの JSON 配列（id 昇順・キーはソート済み・整形出力）
- **ケースファイルは決定的**（同一ソースから何度生成しても diff ゼロ）。生成日時・コミット SHA は index.json のみ
- `multi_hit.json` は連続技と おやこあい、`carried_state.json` は同じ技を続けて使ったときに前の使用（連続技では前の発）から引き継ぐ状態のケース

## スキーマ（schemaVersion 2）

```jsonc
{
  "id": "ability_atk_tough_claws_on",       // 全体で一意（英小文字スネークケース）
  "description": "かたいツメ: 接触技1.3倍",  // 日本語・ゲーム用語のみ
  "tags": ["ability", "ability:Tough Claws"],
  "input": { "level": 50, "attacker": {...}, "defender": {...}, "move": {...}, "context": {...} },
  "expected": {
    "isImmune": false,
    "minDamage": 103, "maxDamage": 123,
    "allDamages": [103, ...],               // 1 発の結果: 16 要素、昇順
    "typeEffectiveness": 1.0                // 参考情報（比較必須ではない）
  }
}

// 2 発以上の結果（連続技・おやこあい）
{
  "id": "multi_hit_independent_rolls",
  "input": { ..., "hitCount": 2 },
  "expected": {
    "isImmune": false,
    "minDamage": 48, "maxDamage": 56,       // 合計の最小・最大（発ごとの最小・最大の和）
    "hitDamages": [[24, 24, ...], [24, 24, ...]],  // 発ごとの 16 通り。乱数 85 → 100 の順（並べ替えない）
    "typeEffectiveness": 1.0
  }
}
```

schemaVersion 1 からの変更点:

- 入力に省略可能な `hitCount`（連続技の発数）。あれば連続技の入口（`calculateMultiHit`）でその発数ぶんを、無ければ単発の入口（`calculate`）で計算する
- 期待値は `allDamages` と `hitDamages` のどちらか一方だけを持つ。1 発の結果は `allDamages`（16 要素、昇順）。2 発以上の結果（`hitCount` が 2 以上、または単発の入口で おやこあい が発動して親・子の 2 発になったとき）は `hitDamages`（発ごとの 16 通り）。v1 の「合成分布 256 要素の `allDamages`」は無くなった
- context の項目の増減（下の表）。`isParentalBondSecondHit` は削除（おやこあい の子は計算本体が付ける）

### 比較規約

- 比較必須: `isImmune` / `minDamage` / `maxDamage` と、`allDamages` か `hitDamages` の一方
- `allDamages` は **両側を昇順にして比較**する（16 通りは乱数 85 → 100 の順に出るが、昇順とは限らない。最終ダメージの 16 ビット切り詰めをまたぐと、大きい乱数のほうが小さい値になる）
- `hitDamages` は**発数と、各発の 16 通りを乱数の順のまま比較**する（並べ替えない）。乱数は発ごとに独立で、合計の分布は発ごとの 16 通りの畳み込みになる
- `minDamage` / `maxDamage` は 1 発なら 16 通りの最小・最大、2 発以上なら合計の最小・最大
- `isImmune: true` のとき 16 通りは全 0。無効・失敗時は `hitCount` にかかわらず、0 が 16 個の `allDamages` を出力する（`hitDamages` は出さない）
- `typeEffectiveness` は実装が公開していなければ比較省略可

### 入力（自己完結・データファイル非依存）

トークンは既存アプリ JSON（pokemon.json / moves.json）と同一表現。
**デフォルト値と等しいフィールドは省略される**。省略時の既定値:

| フィールド | 既定値 | 備考 |
|---|---|---|
| `input.level` | 50 | Champions 固定 |
| `input.hitCount` | 省略（単発の入口） | 連続技の発数。schemaVersion 2 で追加 |
| combatant `.types` | 常に出力 | 英小文字（"fire" 等） |
| combatant `.ability` | "None" | **nameEn**（EffectResolver のマッチキー） |
| combatant `.item` | null | nameEn |
| combatant `.nature` | "serious" | 英名小文字 |
| combatant `.natureOverrides` | 省略（空） | stat 名（`attack` / `defense` / `spAttack` / `spDefense` / `speed`）→ 補正値（1.1 / 1.0 / 0.9）の辞書 `{"attack": 1.1}`。指定した stat は `nature` の補正の代わりにこの値を乗じる（`1.0` の明示は nature の補正を打ち消す）。`hp` キーは無視（HP に性格補正は無い）。タグ `nature_override` |
| combatant `.evs` / `.ranks` | 全 0 | 非 0 のみのスパース辞書 `{"attack": 32}`。EV は 0..32（**直接加算**、本家の /4 ではない）。IV は全実装 31 固定 |
| combatant `.status` | null | "burn" / "paralysis" / "poison" / "badPoison" / "sleep" / "freeze" |
| combatant `.weight` | 50.0 | kg（重さ依存技用） |
| combatant `.speciesId` | 0 | ポケモンの図鑑 id（pokemon.json の `id`）。種族で効果が決まるもの（でんきだま = 25、レイジングブル = パルデアのケンタロス 10250〜10252）のケースだけ出力する。0 は「指定なし」 |
| combatant `.megaStones` | 省略（空） | この種族がメガシンカに使うメガストーン（道具の nameEn。アプリのメガストーンはメガシンカ後の姿の名前で、例 `"lopunny-mega"`）の配列。空でないときだけ出力する。持ち主のメガストーンは はたきおとす で奪えない（威力 1.5 倍にならない）。メガシンカの前後とも同じ。検算では `speciesId` の種族がそのメガストーンの持ち主であることを求める |
| move `.id` | 0 | 特殊挙動判定に id を使う技（473 サイコショック等）のみ実 id |
| move `.power` | 出力（null = 威力なし） | 固定ダメージ技等 |
| move `.flags` | 全 false | true のみのスパース辞書。キーは MoveFlags と同名 |
| move `.powerType` | "fixed" | "fixedDamage" / {"variable": "grassKnot"}（moves.json と同形式） |
| move `.hits` | "single" 相当（省略） | {"fixed": 3} / {"min": 2, "max": 5}。元から連続する技かどうか（おやこあい の発動判定に使う）。何発ぶんを計算するかは `input.hitCount` で決まる |
| context 各フィールド | BattleContext の既定値 | フィールド名は Swift の BattleContext と同名。bool は false、`defenderIsFullHP` のみ true、HP 比率は 1.0、整数は 0 |

schemaVersion 2 で足した context のフィールド:

| フィールド | 意味 |
|---|---|
| `defenderUsedGlaiveRush` | 相手が きょけんとつげき を使った後（受けるダメージが最終補正で 2 倍） |
| `metronomeConsecutiveUses` | 攻撃側が同じ技を続けて使った回数（0 が 1 回目）。攻撃側が メトロノーム を持つときだけ効く |
| `attackerMovesLast` | 攻撃側がこのターンの最後に動く（アナライズ の発動条件） |
| `defenderSwitchedIn` | 相手がこのターンに交代で出てきた（はりこみ の発動条件） |
| `defenderHalfBerryConsumed` | 防御側が持つ 半減きのみ を使い切った（道具が 半減きのみ のときだけ道具なしとして計算）。防御側の特性が ぶきよう なら きのみ を使わないので、印があっても道具を持ったまま計算する |
| `manualHalfBerryConsumed` | 画面の「半減きのみ」の切り替えぶんを使い切った（切り替えを無いものとして計算。防御側の道具は残る） |
| `normalGemConsumed` | 攻撃側の ノーマルジュエル を使い切った（道具が ノーマルジュエル のときだけ道具なしとして計算）。攻撃側の特性が ぶきよう なら ジュエル を使わないので、印があっても道具を持ったまま計算する |
| `defenderDefenseRankChange` | 防御側の ぼうぎょ ランクの変化ぶん（じきゅうりょく・くだけるよろい）。実際のランクに足して ±6 で止める |
| `defenderSpeedRankChange` | 防御側の すばやさ ランクの変化ぶん（くだけるよろい）。実際のランクに足して ±6 で止める |
| `defenderHurtThisTurn` | 相手がこのターンに既にダメージを受けている（ダメおし の威力 2 倍の条件）。既定は false で、true のときだけ出力する。おやこあい の子は、親が当たった後なので印が無くても被弾済みとして計算する |

### タグ規約

- カテゴリ: `basic` / `rounding` / `stats` / `context` / `weather` / `terrain` / `ability` / `item` / `special_move` / `multi_hit` / `carried_state` / `mega` / `regression`
- 特性ケース: **`ability:<nameEn>`**（発動・非発動の両方に付与）
- アイテムケース: **`item:<nameEn>`**
- 機能タグ（スネークケース）: `double_battle` / `doubles` / `weather_override` / `skin` / `ruin` / `aura` / `paradox_boost` / `parental_bond` / `unaware` / `mold_breaker` / `half_berry` / `expert_belt` / `hp_dependent` / `weight_dependent` / `speed_dependent` / `rank_dependent` / `fixed_damage` / `psyshock` / `body_press` / `foul_play` / `nature_override` / `weather_ball` / `terrain_pulse` / `flying_press` / `freeze_dry` / `knock_off` / `walls` / `critical` / `burn` / `rank` / `immunity` / `stab` / `grounding` / `glaive_rush` / `minimize` / `assurance` 等
- タグはケースの分類と、iOS リポジトリの `tools/golden-gen` の網羅チェック（特性・道具とタグの突き合わせ）に使う

## ベクターの取得（検証テスト側の仕様）

iOS の `PokeLaboTests/GoldenVectorTests` は次の順でディレクトリを探す。

1. 環境変数 `POKELABO_DATA_DIR` があれば `$POKELABO_DATA_DIR/golden/damage`（xcodebuild からは `TEST_RUNNER_POKELABO_DATA_DIR` で渡す）
2. なければ sibling checkout（`~/projects/pokelabo-data`）を探索
3. 見つからなければ「pokelabo-data が見つかりません。~/projects/pokelabo-data を checkout するか POKELABO_DATA_DIR を設定してください」で fail（silent skip 禁止）
4. `index.json` の `schemaVersion` が非対応なら fail

デコーダは生成側（`tools/golden-gen`）と共有せず、この文書に基づいて独立に実装している（文書自体の検証を兼ねる）。

## 対象外（既存ユニットテストの担当）

- 確定数・撃破確率（使用をまたいで残り HP や状態を進める計算）、HP% 読み・メガ切替 UI 等のアプリロジック
- データファイル（pokemon.json 等）の整合性検証

## ケース設計の注意（生成側向け）

- **HP 比率（attackerHPRatio / defenderHPRatio）を使うケースは、HP 実数値が比率で割り切れる種族値を選ぶ**
  （例: HP 種族値 105 → 実数値 180）。割り切れないと「比率を直接使う実装」と「現在HPに量子化してから
  比率を再計算する実装」で ±1 の差が出る（実装ドリフトではなくケース設計の問題）
- **ミューテーション確認**（補正値を故意に変えて検知テスト）をする場合、±1 の変異（5325→5324 等）は
  丸めの量子化以下で最終ダメージが変わらないことがある。明確に異なる補正値（5325→6144 等）を使う
- 検算（`@smogon/calc`）で比べられないケースは、除外表（iOS リポジトリの `tools/calc-check/exclusions.json`）に理由を書き、期待値を変えた・新しく足したケースには Showdown の式で求めた発ごとの 16 通りをケース定義（`withIndependentRolls`）に持たせる
