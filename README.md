# ha-heating-boiler-kerosene

石油暖房ボイラーの消費電力から、灯油の使用量を推定する Home Assistant パッケージです。

対象機種はサンポット CUG-166CSR（暖房出力 15.6kW）です。この機種は火力を調整せず、常に最大火力で点火と消火を繰り返します。そのため「燃焼している時間」に「1時間あたりの灯油消費量」を掛ければ、灯油の使用量を推定できます。燃焼しているかどうかは、スマートプラグなどで測ったボイラーの消費電力から判定します。

## 構成

```
.
├── packages/
│   └── heating_boiler.yaml        # センサー・ヘルパー一式
├── dashboards/
│   └── heating_boiler_card.yaml   # ダッシュボード用カード
├── configuration.example.yaml     # configuration.yaml への追記例
└── README.md
```

## 前提

- ボイラーの消費電力を測るセンサー（W単位）があること
  - このリポジトリでは `sensor.hoirashi_hoirashi_deng_you_hoira_dian_li` を使っています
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

## 今後の拡張案

- 外気温センサーを追加し、暖房デグリーアワーで割って補正した燃焼率を出す（外気温の違いを除いて、設定変更や対策の効果を比べるため）
