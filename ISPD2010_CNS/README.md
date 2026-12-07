# ISPD 2010 High Performance Clock Network Synthesis Contest 測資

來源：[ISPD 2010 High Performance Clock Network Synthesis Contest](https://www.ispd.cc/contests/10/ispd10cns.html)（IBM Research 的 Cliff Sze 主辦，Intel 與 ACM SIGDA 贊助）。2026-12-07 從官方網站下載，內容沒有修改。官方網頁沒有寫使用或轉散布條款。

## 題目

給定 clock source、clock sink（位置與負載電容）、兩種 inverter、兩種 wire 和阻擋區，建出 clock network。阻擋區不能放 inverter，但 wire 可以跨過。在 slew 上限與 local clock skew 上限內，比誰的總電容（inverter 加 wire，代表功耗）最小。

skew 和 slew 用 ngspice 跑 Monte Carlo 模擬：每個 inverter 的 VDD 在 ±7.5% 內、每段 wire 的寬度在 ±5% 內隨機變動。local clock skew 只計算距離 600 µm 以內的 sink 對。製程模型是官方調整過的 PTM 45nm HP。

## 測資

8 個官方測資取自 IBM 與 Intel 微處理器的實際 clock 設計：

| 測資 | 晶片範圍（mm） | clock sink | 阻擋區 | local skew 上限（ps） |
|---|---|---|---|---|
| `01.in` | 8 × 8 | 1,107 | 4 | 7.5 |
| `02.in` | 13 × 7 | 2,249 | 1 | 7.5 |
| `03.in` | 3.07 × 0.49 | 1,200 | 2 | 4.999 |
| `04.in` | 2.13 × 2.69 | 1,845 | 2 | 7.5 |
| `05.in` | 2.32 × 2.55 | 1,016 | 1 | 7.5 |
| `06.in` | 1.95 × 0.89 | 981 | 0 | 7.5 |
| `07.in` | 2.54 × 1.45 | 1,915 | 0 | 7.5 |
| `08.in` | 1.84 × 1.63 | 1,134 | 0 | 7.5 |

8 個測資的 slew 上限都是 100 ps，每個都做 500 次模擬。

`final_results/intel.tar.gz` 另有 11 個從 Intel 設計粗略衍生的額外測資（`intel1.txt`–`intel11.txt`，140–1,917 個 sink）。它們只有晶片範圍、source 和 sink，沒有 wire／inverter 庫和限制；x 座標以 poly pitch、y 座標以 row site 高度、負載以最小 inverter 的電容為單位。

## 檔案

| 路徑 | 內容 | 官方來源 |
|---|---|---|
| `final_results/benchmarks/01.in`–`08.in` | 8 個官方測資 | `final_results.tar.gz` |
| `final_results/intel.tar.gz` | 11 個 Intel 衍生測資 | `final_results.tar.gz` |
| `final_results/README.txt` | 官方壓縮檔的說明（提到的 `teams/` 與評分腳本沒有放在這裡，見下方） | `final_results.tar.gz` |
| `starter_package/explain_format.txt` | 輸入、輸出檔格式說明 | 網站 `starter_package/` |
| `starter_package/ispd10cnsSample.in`、`ispd10cnsSample.out` | 7 個 sink 的範例輸入與範例解 | 網站 `starter_package/` |
| `starter_package/clkinv0.subckt`、`clkinv1.subckt` | 兩種 inverter 的 SPICE subcircuit，測資的 buflib 會用到 | `starter_package.zip` |
| `starter_package/notes.txt` | 範例包與評分腳本的使用說明（沿用 2009 年版，部分提到的檔案不在包裡） | `starter_package.zip` |
| `docs/ispd10-cns-contest.pdf`、`ispd10-cns-contest.txt` | 比賽公告（Call for Participation） | 網站 |
| `docs/ISPD2010-cns-contest-v3.pdf` | 比賽結果與測資說明簡報 | 網站 |
| `docs/ispd10cns.html` | 比賽官方網頁存檔 | 網站 |
| `docs/cpu.txt` | 評測機器的 CPU 資訊 | 網站 |
| `examples/clkinv1.spice`、`clkinv1.out`、`clkinv1_slew80.jpg`、`inv_para.jpg` | 官方網頁上的 inverter 模擬範例 | 網站 |

整個資料夾約 3 MB。網站來源的網址都是 `https://www.ispd.cc/contests/10/` 加上檔名。

## 使用

```bash
cd ISPD2010_CNS
sha256sum -c SHA256SUMS
mkdir -p intel && tar -xzf final_results/intel.tar.gz -C intel
```

要照官方方式評分，還需要評分腳本 `eval2010v07.pl`、`starter_package.zip` 裡的模型卡 `tuned_45nm_HP.pm`，以及 ngspice（見下節）。

## 沒有收錄的檔案

- 官方評分腳本 `final_results/eval2010v07.pl`，以及整包 [`starter_package.zip`](https://www.ispd.cc/contests/10/starter_package.zip)（含舊版評分腳本 `eval2010.pl` 和 `tuned_45nm_HP.pm`）：屬於程式和第三方模型，放在不公開的 eda-benchmarks-private。
- 各隊的解與模擬記錄 `final_results/teams/`（10 隊，解壓後約 794 MB）：不是測資本身。需要時下載官方 [`final_results.tar.gz`](https://www.ispd.cc/contests/10/final_results.tar.gz)（758,471,863 bytes，SHA-256 `92680c0b218a8d90afea134169df3c72b4b3a094cc205314794415c54165df70`）；上表 `final_results/` 開頭的檔案都是從這包解出來的。
- ngspice（第三方程式）：<http://ngspice.sourceforge.net/>。官方簡報寫比賽用 ngspice 第 20 版。
- 原版 PTM 45nm HP 模型卡：官方網頁連到 <http://www.eas.asu.edu/~ptm/modelcard/HP/45nm_HP.pm>。

## 用到這套測資的研究

- Contango 2.0（ICCAD 2010）：在這套 IBM 與 Intel 的 45nm 測資上贏過比賽的優勝隊伍。
