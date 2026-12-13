# Lectures on Interdisciplinary Topics

学際的なテーマを扱った講義やゼミで書いたプログラムとレポートをまとめたリポジトリです。
微分方程式モデルの数値計算と可視化、多項式の計算、労働法ゼミのレポートなどを含みます。

*Programs and reports from interdisciplinary lectures and seminars: numerical simulations of differential-equation models, a polynomial GCD calculator, and a labor law seminar report.*

| フォルダ | 内容 |
|----------|------|
| `van_der_Pol/` | van der Pol 方程式のベクトル場と解軌道のプロット、アニメーション（Jupyter Notebook） |
| `OV_model/` | 路面状態の減衰項を加えた OV モデルのシミュレーション |
| `EuclideanAlgorithm_Polynomial/` | 多項式のユークリッドの互除法（SymPy） |
| `Pell_equation/` | 「ペル方程式と縮小写像」のレポート（PDF） |
| `Python_ICT/` | 2つのテキストファイルを1行ずつ交互に結合するスクリプト |
| `labor_law_seminar/law_study/` | 労働法ゼミのレポート（Typst）、分析用ノートブック、合宿発表のスライド |

## van der Pol の微分方程式

**van der Pol の微分方程式**  
$$\frac{d^2x}{dt^2} - \mu(1-x^2)\frac{dx}{dt} + x = 0 $$

のベクトル場と解軌道を、x-y平面上にプロットするプログラムです。  


![animation](van_der_Pol/van_der_pol_animation.gif)

## OVモデルの拡張  
**OVモデル（Optimal Velocity Model）の微分方程式**  
$$　X_n'' = a \left( V (X_{n+1} - X_n) - X_n' \right) $$


**路面状態（damping）のパラメータを新たに追加した拡張モデル**

$$　X_n'' = a \left( V (X_{n+1} - X_n) - X_n' \right) - damping \times X_n' $$

## 実行に必要なもの

プログラムは Python 3 で動きます。
数理モデルのノートブックとスクリプトには `numpy`、`scipy`、`matplotlib`、`sympy` が必要で、
アニメーション表示のノートブックは `tkinter` も使います。

```bash
pip install numpy scipy matplotlib sympy
```

労働法ゼミの分析用ノートブックでは、さらに `pandas`、`scikit-learn`、`statsmodels`、`torch`、
`networkx`、`seaborn`、`japanize-matplotlib`、`mlxtend` を使います。
レポート本体（`main.typ`）は [Typst](https://typst.app/) でコンパイルします。

## ライセンス

プログラム（`*.py` と `*.ipynb`）は [MIT License](LICENSE) で公開しています。

レポートやスライドなどの文書（`Pell_equation/checked.pdf`、`labor_law_seminar/law_study/` の
`main.typ`・`main.pdf`・`figs/`・`.pptx`）は MIT License の対象外で、著作権は各著作者に帰属します。
スライドには他の発表者が作成した部分と、出典を記載した図表の引用が含まれています。

### 第三者の素材

- `labor_law_seminar/law_study/libs/mscs/` と `libs/rengo/` の `lib.typ` は、
  Shunsuke Kimura 氏の [typst-jp-conf-template](https://github.com/kimushun1101/typst-jp-conf-template)
  （MIT No Attribution License）に由来します。`libs/rsj-conf/lib.typ` はこれを改変したものです。
- 同じフォルダの `sice.csl` と `rengo.csl` は同テンプレートに含まれる引用スタイルで、
  [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) で提供されています。
  著作者とライセンスの表記は各ファイルの `<info>` に残しています。
