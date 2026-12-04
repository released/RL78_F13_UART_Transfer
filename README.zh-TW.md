# RL78_F13_UART_Transfer

[繁體中文](README.zh-TW.md) | [English](README.md)

R5F10BMG 的獨立 UART ISP 通訊測試範例，測試期間不擦寫 Flash。此專案包含自己的來源碼、設定與建置工具。

## 硬體與介面

| 項目 | 設定 |
| --- | --- |
| Clock | X1 4 MHz／CPU 32 MHz |
| 更新介面 | UART1 TX／RX P74／P75，115200 8-N-1 |
| 診斷 Log | UART0 TX／RX P15／P16，115200 8-N-1 |
| 更新 interrupt | UART1 RX vector 0x40 |
| Timer vector | 0x1E |
| Flash 實作 | FSL Type01，Flash-busy 呼叫鏈從 RAM 執行 |

- Vector 值為實體 byte 位址，不是 channel 編號。UART0 只傳送文字。
- UART 的 TX／RX 交叉連接，SCL／SDA 同名相接並使用相容電壓的上拉。須共地並確認邏輯電位。

## 映像與中斷所有權

- Boot 區域為 0x0000..0x1FFF，共 8 KiB，至少保留 512 bytes 餘裕。
- App 向量位於 0x2000..0x20FF。Metadata 位於 0x2100..0x21FF，共 256 bytes。App code 從 0x2200 開始。
- 完整 App BIN 上限為 119 KiB。0x1FC00..0x1FFFF 為保護區。映像大小包含向量、metadata、padding 與四個 bytes 的 CRC32。
- Boot 持有實體向量。AA 選擇 Boot handler，55 透過 App table 轉送。一般 handler 使用 RETI，BRK 保留 RETB。

## 設定與應用程式編輯

- `image_metadata_config.h`：中立的 MCU／Flash／format／Boot identity。
- `isp_transport_config.h`：選用的 ISP bus／protocol 設定，metadata reader 使用相同值。
- `boot_app_handoff.h`：保留 RAM 與 AA／55 owner。
- `hal/isp/`：protocol 與 transport runtime。`hal/device/` 與 `hal/flash/` 負責 hardware adapters。
- `image_metadata.c/.h`、`image_metadata_profile.c`：獨立 parser 與 expected profile。

ISR 不執行封包解析、Flash 操作或格式化 Log。

## 建置與檔案

以 CS+ 與 CC-RL 開啟此工程的 `.mtpj`，執行 **Build / Rebuild**。既有工程建置 hooks 會自動執行。

<details><summary>選用命令列建置</summary>

可直接使用已安裝的 CS+／CC-RL 建置。以下為在工程根目錄透過 Windows PowerShell 執行的替代入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

</details>

- 不同 CS+ 安裝路徑可使用 `-Compiler <CubeSuite+.exe>`。韌體編寫與建置不需要 Python 或 JSON editor。
- 產生的 INC／identity 檔案為輸出，不作為設定輸入。App／Transfer wrapper 只建置各自工程。

| DefaultBuild 內的檔案 | 用途 |
| --- | --- |
| `RL78_F13_UART_Transfer.hex` | 以燒錄器安裝、由自己的 reset 入口啟動的獨立診斷映像 |

此檔不是 App 更新 BIN，也不是 Boot-only HEX。它回報 Device／protocol identity，不回報已安裝的 Boot／App metadata。

## Tool 操作與協定

- App／Transfer 可透過選用的 command 0x25 提供 UART 診斷。
- Device RX errors／drops、TX timeouts 與 queue snapshot，和 Bridge counter 分開計算。
- 欄位說明見 [diagnostic fields](https://released.github.io/slide_boot_loader_for_RL78/serial-device.html#serial-uart-diagnostics)。

1. 以燒錄器安裝 standalone HEX。
2. 在 Tool 選擇 **UART / Xmodem > Custom Transfer**，再執行 **Discover Test Target > Transfer Test**。

- 測試不需要 BIN。
- Flash 更新命令與 ENTER 會被拒絕。
- INFO capability 0x10 識別此角色。

本地 [協定參考](PROTOCOL.md) 說明 byte layout 與 transport 行為。[Tool 操作與接線](https://released.github.io/slide_simple_renesas_isp_tool/#uart-device-operation) 提供共用流程與報告入口。

離線建置與 model 結果，不能代表電氣、實體 IRQ／Flash、動態 stack、restart 或斷電情境已通過實板驗證。

## 工程入口

- `custom_func.c` 提供 `hardware_init()` 初始化與 `loop()` 前景服務。應用程式的初始化與前景工作放在這些 callback，保留既有通訊 service 呼叫。
- 所選的 main／startup adapter 管理入口與交接。
- 產生的周邊原始檔留在 `src/`。使用 Code Generator 或 Smart Configurator 後，保留 MTPJ 的來源檔選擇，再重建檢查映像與向量。

## 專案配置與獨立建置

此專案包含自己的來源碼、設定 header 與建置工具，不需要相鄰的 Boot、App 或 Transfer checkout 才能編譯。資料夾名稱須與 `.mtpj` 檔名相符，必要時移除 ZIP 下載附加的尾碼。可在 CS+ 執行 Rebuild，或使用以下本地 PowerShell 入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

| 位置 | 責任 |
| --- | --- |
| `custom_func.c` | `hardware_init()` 初始化、`loop()` 週期工作與 runtime orchestration |
| `hal/can` | 此專案使用的 CAN service、controller driver 與 adapter |
| `hal/device` | Device、clock、peripheral 與 CPU handoff APIs |
| `hal/image` | Metadata parser／profile、映像驗證與軟體 CRC |
| `hal/flash` | 所選映像需要的 Flash 存取與 geometry APIs |
| `hal/isp` | Update／Transfer protocol 與 transport APIs |
| 根目錄設定 header | 本地 MCU／Flash、handoff 與通訊契約 |
| `tools` 與根目錄 PowerShell helpers | 本地 metadata／IRQ 產生與已連結映像檢查 |
| `src` | Code Generator 或 Smart Configurator 周邊原始碼 |

- 只有目前 CS+ 專案設定註冊的原始檔會參與連結。
- 產生的 main／vector 實作不得成為第二個有效入口。
- 程式碼產生後，保留 `custom_func.c` callbacks 與所選 startup adapter。

- Boot 與 App 各自持有本地契約。安裝配對映像時，MCU、Flash layout、image format、IRQ ABI、handoff 與通訊設定須相容。
- App release 在 App 專案的 `app_image_config.h` 與 `app_irq_handlers.h` 編輯。重建所選 App 後，重新產生 metadata、vectors、update BIN 與 timing BINs。
- App-only 建置不需要 Boot sources，也不改寫 Boot。選用的合併映像封裝可在 validated Boot artifacts 存在時讀取它們。

## UART0 本機 console

- 診斷 UART0 使用 115200、8-N-1，UART1 或 I2C 保持為二進位 ISP 資料通道。
- `z` 或 `Z` 在目前回覆完成後要求一般 MCU reset。I2C 的完成條件包含最後 NACK／STOP。
- 前景 RX／TX trace 顯示 16-bit sequence、command、length 與完整有效 payload。`LOG_DROP` 計算丟棄的文字記錄。
- G16 在接受下一個 framed request 前，最多使用既有 packet buffer 服務文字 200 ms。其他 MCU 使用有界 snapshot queue。

## GitHub 更新

- `github_push.bat -DryRun` 預覽 source／image snapshot。
- `github_push.bat` 在符合實板 acceptance 後，更新 PUBLIC `released/RL78_F13_UART_Transfer` 的 main branch。
- 僅 stage 已審查的明確檔案清單與該角色的交付檔，本地 build outputs 保留原處。Repository 建立為一次性設定。

## 角色與啟動流程

- 角色：Transfer。
- [F13／UART Boot／App 流程與平台差異](https://released.github.io/slide_boot_loader_for_RL78/architecture.html#boot-flow-f13-uart)。
- Transfer 使用自己的 programmer HEX，不進入 Flash 更新路徑。
- Boot 與 App 維持配對的映像及 IRQ 契約。
