
# pyEEG

[FOOOF](https://fooof-tools.github.io/fooof/)（Fitting Oscillations & One-Over-F）を使って、神経パワースペクトルを「非周期成分（1/f）」と「周期成分（ピーク）」に分解・パラメータ化するためのプロジェクトです。

## 必要環境

- Python >= 3.11
- [uv](https://docs.astral.sh/uv/)（パッケージ・環境管理）

## 依存パッケージ

- [`fooof`](https://pypi.org/project/fooof/) == 1.1.0
- [`matplotlib`](https://matplotlib.org/) >= 3.11.0

## セットアップ

```bash
# 依存関係のインストールと仮想環境の作成
uv sync
```

## 実行

```bash
uv run python main.py
```

実行すると以下が出力されます。

```
Hello from pyfooof!
```

## 使い方の例

FOOOF でパワースペクトルをフィットする基本的な流れ:

```python
import numpy as np
from fooof import FOOOF

# freqs: 周波数ベクトル, power_spectrum: パワースペクトル
freqs = np.load("freqs.npy")
power_spectrum = np.load("power_spectrum.npy")

# モデルの初期化とフィット
fm = FOOOF()
fm.fit(freqs, power_spectrum, freq_range=[1, 40])

# 結果の表示とプロット
fm.print_results()
fm.plot()
```

## プロジェクト構成

```
pyFOOOF/
├── main.py          # エントリポイント
├── pyproject.toml   # プロジェクト定義・依存関係
├── uv.lock          # ロックファイル
└── README.md
```

## 参考

- [FOOOF ドキュメント](https://fooof-tools.github.io/fooof/)
- [FOOOF GitHub](https://github.com/fooof-tools/fooof)
