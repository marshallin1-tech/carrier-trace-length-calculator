# Carrier Trace Length Calculator

基於 PICMG COM Express (`COM.0 R3.1`) / COM-HPC (`V1.3`) Insertion Loss 規範之底板（Carrier Board）建議走線長度計算器。

## 功能特色
- **單一離線 HTML 檔**：內嵌 SheetJS (`xlsx.full.min.js`)，無需安裝或連網即可於瀏覽器直接開啟使用。
- **Excel 模組走線資料匯入 (`.xlsx`)**：
  - 優先讀取 `All_Signals` 工作表；若無，則自動彙整 `PCIE`、`PEG`、`USB3`、`SATA`、`DDI` 分頁。
  - 自動過濾非 `COM_Insertion_Loss_Calculator` 支援之低速介面（如 `USB2`、`LAN`、`LVDS`、`LPC`）與參考時脈訊號（如 `PCIE_CLK_REF`）。
  - 自動讀取 `Summary!A1` 模組專案標題與 `Module PCB Material` 宣告（若有宣告則自動套用並鎖定 Module 端 PCB 材質選單；若未宣告則開放使用者手動選擇）；重新上傳另一份 Excel 時自動清空並覆蓋現有資料。
- **各分類與 DDI Port 獨立標準設定**：
  - **全域共用設定**：平台（COM Express / COM-HPC）、Module PCB 材質（預設 `Mid-Loss`）、Carrier PCB 材質（預設 `Mid-Loss`）與 Connector 損耗來源。
  - **分類獨立設定**：`PCIE`、`PEG`、`USB3`、`SATA` 各頁籤獨立設定訊號標準（Gen4/5/6 等）、拓撲架構（Device Down/Up、M.2/Cabled）、中繼器模式與 `Target Margin (dB)`。
  - **DDI Port 別設定**：`DDI` 頁籤自動偵測 `DDI1` / `DDI2` / `DDI3` 等 Port，可分別設定為 DisplayPort 1.4 / 2.1 或 HDMI 1.4 / 2.1。
  - **總覽頁 (`總覽 All`)**：彙整各分類目前設定標準與所有支援訊號之建議 Carrier 走線長度。
- **Layout Guide 報告輸出**：支援匯出 `.xlsx`（含 `Summary_Settings` 與 `Carrier_Length_Guide`）、`.csv` 與列印／另存 PDF 版面。

## 使用方式
1. 直接以瀏覽器雙擊開啟 `carrier_trace_length_calculator.html`。
2. 拖放或選擇模組廠提供之 `.xlsx` 走線長度彙整表。
3. 於「全域設定」調整平台與 Module / Carrier PCB 材質，並切換各分類頁籤（含 DDI 各 Port）設定訊號標準與 `Target Margin (dB)`。
4. 切換至 `總覽 All` 或個別分類檢視計算結果，並匯出 Excel / CSV / PDF 作為 Carrier Board Layout Guide。
