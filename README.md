# ha-heating-boiler-kerosene

石油暖房ボイラーの消費電力から、灯油の使用量を推定する Home Assistant パッケージです。

対象機種はサンポット CUG-166CSR（暖房出力 15.6kW）です。この機種は火力を調整せず、常に最大火力で点火と消火を繰り返します。そのため「燃焼している時間」に「1時間あたりの灯油消費量」を掛ければ、灯油の使用量を推定できます。燃焼しているかどうかは、スマートプラグなどで測ったボイラーの消費電力から判定します。

## 構成

```
.
├── packages/
│   ├── heating_boiler.yaml          # 灯油推定のセンサー・ヘルパー一式
│   ├── heating_boiler_weather.yaml  # 外気温補正（デグリーアワー・実効熱損失係数）
│   └── heating_boiler_indoor.yaml   # 室温を使った建物の熱損失係数・Q値相当
├── dashboards/
│   ├── heating_boiler_card.yaml          # 灯油推定カード
│   ├── heating_boiler_ignitions_card.yaml # 時間ごとの点火回数カード
│   ├── heating_boiler_weather_card.yaml  # 外気温補正カード
│   └── heating_boiler_indoor_card.yaml   # 建物の熱損失係数カード
├── configuration.example.yaml     # configuration.yaml への追記例
└── README.md
```

## 前提

- ボイラーの消費電力を測るセンサー（W単位）があること
  - このリポジトリでは `sensor.heating_boiler_power` を使っています
  - 別のセンサーを使う場合は、`packages/heating_boiler.yaml` 内のエンティティIDをすべて置き換えてください

## 導入手順

1. `configuration.yaml` に `configuration.example.yaml` の内容を追記します（packages を設定済みなら不要です）。
2. `packages/heating_boiler.yaml` を Home Assistant の `/config/packages/` に配置します。
3. 「開発者ツール」→「YAML」で設定をチェックし、再起動します。
4. `input_number.boiler_kerosene_rate` に初期値 **1.78** を入力します。
   - 再起動のたびに値が戻らないよう、初期値（initial）はあえて設定していません。
5. `dashboards/heating_boiler_card.yaml` をダッシュボードに手動カードとして追加します。

## 作成されるエンティティ

| エンティティ | 内容 |
|---|---|
| `binary_sensor.heating_boiler_burning` | 燃焼中かどうか（消費電力が115W以上） |
| `sensor.heating_boiler_kerosene_rate` | 灯油消費率（燃焼中は校正値、停止中は0）L/h |
| `sensor.heating_boiler_kerosene_total` | 灯油の累計推定量 L（グラフの元データ） |
| `sensor.heating_boiler_kerosene_daily` / `_monthly` | 日別・月別の灯油推定量 L |
| `sensor.heating_boiler_burn_time_today` | 本日の燃焼時間 h |
| `sensor.heating_boiler_ignitions_today` | 本日の点火回数 |
| `sensor.heating_boiler_ignitions_total` | 点火回数の累計（時間ごとの統計グラフの元データ） |
| `sensor.heating_boiler_ignitions_hourly` | 現在の1時間（毎時0分にリセット）の点火回数 |
| `sensor.heating_boiler_average_burn_seconds_today` | 本日の平均燃焼時間 s（ショートサイクルの指標） |
| `input_number.boiler_kerosene_rate` | 校正値（1時間燃焼したときの灯油量 L/h） |

## 燃焼判定の閾値

実際の測定値から、115W以上を「燃焼中」としています。

| 状態 | 消費電力 |
|---|---|
| 待機 | 約90W |
| ポストパージ（消火後の送風） | 約110W |
| 燃焼中 | 約120〜130W |
| 点火時 | 130〜180W |

ポンプの動作などで待機時の電力が115Wを超える場合は、閾値を調整してください。

## 校正

初期値の1.78L/hは、次の式で求めた推定値です。

```
15.6kW ÷ 熱効率0.86 ÷ 灯油の発熱量10.2kWh/L ≒ 1.78 L/h
```

給油のたびに、次の式で計算し直して入力してください。

```
校正値 = 実際の給油量(L) ÷ 前回給油からの燃焼時間(h)
```

燃焼時間は、`sensor.heating_boiler_kerosene_total` の増加量を今の校正値で割れば求められます。

## 外気温補正（heating_boiler_weather.yaml）

同じ設定でも、寒い日ほど灯油の使用量は増えます。外気温の影響を除いて、設定変更や対策の効果を比べるためのセンサーです。

### 前提

- 外気温センサーのエンティティIDを `sensor.outdoor_temperature_jma_sapporo` にしてください（気象庁の観測値などを使えます）。
- 導入後、次の2つを入力します。
  - `input_number.heating_degree_base_temp`（基準温度）: **18**
  - `input_number.boiler_efficiency`（ボイラー効率）: **0.86**

### 作成されるエンティティ

| エンティティ | 内容 |
|---|---|
| `sensor.heating_degree_rate` | 基準温度と外気温の差（外気温が基準温度以上なら0）K |
| `sensor.heating_degree_hours_total` / `_daily` | 暖房デグリーアワーの累計・日別 K·h |
| `sensor.heating_boiler_kerosene_per_degree_hours` | デグリーアワー100あたりの灯油量（毎日23:59:30に確定） |
| `sensor.heating_effective_heat_loss_coefficient` | 実効熱損失係数 W/K（毎日23:59:30に確定） |
| `sensor.outdoor_temperature_daily_mean` | その日の平均外気温（基準温度以下の時間で計算、23:59:30に確定） |

### 実効熱損失係数の意味

外気温が1℃下がるごとに、家が必要とする暖房の熱量（W）です。次の式で計算します。

```
灯油量(L) × 10.2kWh/L × ボイラー効率 × 1000 ÷ デグリーアワー(K·h)
```

室内で発生する熱（人・家電・日射）の影響は基準温度に含めて考えているので、建物だけの熱損失係数とは一致しません。日ごとの値を並べて、対策の前後で下がったかどうかを見る使い方をします。

この値に「基準温度 − 設計外気温」を掛けると、その外気温で必要な暖房能力の目安が計算できます。

### 注意点

- 気象庁の観測点と自宅では、気温が数℃違うことがあります（特に晴れた冬の夜）。日ごとの比較には問題ありませんが、必要な暖房能力を求めるときは、この差を考慮してください。
- 日別の値は、23:59:30に確定する前に再起動すると、その日の分が記録されないことがあります。

## 室温を使った建物の熱損失係数（heating_boiler_indoor.yaml）

外気温補正（heating_boiler_weather.yaml）は基準温度を18℃に固定して計算します。このパッケージは室温の実測値を使うので、室温を変えた日でも建物の性能を比べられます。

### 前提

- 室温センサー: `sensor.switchbot_temperature_dining`
- 外気温センサー: `sensor.outdoor_temperature_jma_sapporo`
- ホットカーペットの消費電力センサー: `sensor.ikea_grillplats_living_hotcarpet`（W）
- `heating_boiler.yaml` と `heating_boiler_weather.yaml` を導入済みであること（灯油量とボイラー効率を使うため）
- 導入後、次の2つを入力します。
  - `input_number.internal_heat_gain`（その他の室内で出る熱）: **500**（W、人・家電・調理・照明などの1日平均の目安。ホットカーペットは実測値を自動で加えるので含めない）
  - `input_number.heated_floor_area`（暖房している床面積）: **150**（m²）

### 作成されるエンティティ

| エンティティ | 内容 |
|---|---|
| `sensor.heating_indoor_outdoor_delta` | 室温と外気温の差 K |
| `sensor.heating_indoor_degree_hours_total` / `_daily` | 内外温度差の時間積算 K·h |
| `sensor.building_heat_loss_coefficient` | 建物の熱損失係数 W/K（毎日23:59:30に確定） |
| `sensor.building_q_value` | Q値相当 W/m²K（毎日23:59:30に確定） |
| `sensor.indoor_outdoor_delta_daily_mean` | その日の平均の内外温度差 K（毎日23:59:30に確定） |
| `sensor.heating_delivered_heat_daily` | その日にボイラーから届いた熱 kWh（毎日23:59:30に確定） |
| `sensor.heating_hotcarpet_energy_total` / `_daily` | ホットカーペットの電力量の累計・日別 kWh |
| `sensor.internal_heat_gain_daily_mean` | その日の室内で出た熱の平均 W（ホットカーペット＋その他、毎日23:59:30に確定） |

### 計算式

```
熱損失係数(W/K) = （灯油量(L) × 10.2kWh/L × ボイラー効率 × 1000
                   + ホットカーペットの電力量(kWh) × 1000
                   + その他の室内で出る熱(W) × 時間(h)）÷ 内外温度差の積算(K·h)
Q値相当(W/m²K) = 熱損失係数 ÷ 暖房している床面積
```

### 注意点

- 室温センサーが1か所（ダイニング）なので、家全体の平均室温とは少し違います。ほかの部屋の室温が低ければ、熱損失係数は実際より小さめに出ます。
- その他の室内で出る熱は目安の値です。この値を変えると熱損失係数も変わるので、日ごとの比較では同じ値のまま使ってください。
- 室温センサーや外気温が利用不可になった時間は積算されません。その日の値は実際より大きめに出ることがあります。
