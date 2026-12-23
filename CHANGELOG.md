# Changelog

## v2.4.0

- Open WebUI 升到 `v0.14.3`（`shared/images.lock` 換 digest）。上游 0.14.1、0.14.2、0.14.3 都標示含安全修正、建議盡快更新（細節待 CVE 公告）。新功能包括可儲存與分享的互動產物（Library > Artifacts）、多人畫布、首頁小工具。與 NAS 使用情境相關的修正：0.14.3 修正以 HTTP 開啟且關閉 WebSocket 時回覆不會逐字顯示，以及登入更新期間關閉或重新整理分頁後，新分頁空白最多 15 秒的問題。
- **Open WebUI 這版有資料庫遷移，升級後不能退回 0.14.0。** 第一次啟動會跑 6 個遷移（封存使用者、筆記連結與歷史、畫布、產物、釘選、nonce 資料表）。要保留退路，請在升級前備份 Open WebUI 的資料目錄（`WEBUI_DATA_PATH`）。
- **升級前請先檢查資料夾記憶。** 存在共享資料夾裡的記憶原本只有自己看得到，0.14.1 起改為資料夾成員共用，既有的也包含在內。不想公開的請在升級前刪除。
- **登入方式改變（0.14.2）**：升級後瀏覽器要重新登入。瀏覽器登入預設最長四週，原本把有效期設成 0 或 -1（永不過期）的，改以 `SESSION_MAX_AGE` 為準（預設 90 天）。瀏覽器登入不再回傳 token，管理員也不能再從介面複製 JWT，腳本請改用 API 金鑰。建立或更換 API 金鑰前，需在五分鐘內登入或驗證過身分。以反向代理提供 HTTPS 時，代理要把原始的 HTTPS 通訊協定轉送給 Open WebUI。
- **其他不相容變更**：ColBERT 重排序模型所需的 `colbert-ai` 不再內建；`ENABLE_ORJSON` 失效，改用 `ENABLE_JITER`；內建工具 `create_tool`、`view_note` 改為 `manage_tool`、`manage_note`，`/api/v1/folders/shared` 併入 `/api/v1/folders/`，直接呼叫這些工具或 API 的整合要跟著修改。
- Ollama 升到 `0.40.25`。這段期間與 Linux 相關的變更：GGUF 模型的回覆中途中斷時回報錯誤，不再當成完整回覆；OpenAI 相容 API 的工具呼叫更可靠，並支援 `max_completion_tokens`；registry 回應格式異常時，拉取或推送不再讓伺服器當掉；Qwen 模型在沒有要求工具時，不再因格式錯誤的工具呼叫而報錯；新增 Nemotron 3.5 Decision、d3.1-nano、Clef 2、MolmoWeb2 等模型支援；llama.cpp 隨之更新。映像仍含 `cuda_v12` 與 `cuda_v13`。
- 升級時會在背景下載兩個新映像，舊版繼續服務，下載完成後兩個容器各重建一次；模型與聊天資料保留。在 QuTS hero h6.1.0、CPU 不支援 AVX、裝有 NVIDIA 顯示卡的 NAS 上由 v2.3.0 實測升級：映像已預拉時網頁中斷約 5 分鐘（期間 NAS 有其他測試負載），Open WebUI 完成 6 個遷移，既有的 4 個聊天、12 則訊息全數保留；另以全新安裝確認，從區網以 HTTP 開啟時，登入、重新整理與開新分頁都維持登入狀態。Ollama 認到顯示卡，生成為 100% GPU。
- **NVIDIA 驅動 580 以上的 NAS，模型第一次載入可能要好幾分鐘。** Ollama 會依驅動版本自動選用 `cuda_v13`。在上述 NAS（驅動 580.159、RTX A2000 12GB）以 12B 模型實測，第一次回覆要約 217 秒，改用 `cuda_v12` 為 12 秒，載入後的生成速度相同（約 16 tok/s）。Ollama 0.40.21 也一樣，不是這版造成的。遇到時可在 `.conf` 設定 `OLLAMA_EXTRA_ARGS="-e OLLAMA_LLM_LIBRARY=cuda_v12"`，再執行 `sudo /etc/init.d/openwebui-ollama.sh restart`。
- 兩個新映像各約 5 GB，加上舊版映像，Container Station 的磁碟空間可能不足，拉取時會出現 `no space left on device`。升級前請確認有足夠空間，並可移除不再使用的舊映像。
- ghcr.io 有時對單一連線限速，Open WebUI 映像可能拉取很久或中斷。背景下載最多嘗試 3 次，都失敗時舊版照常服務；之後可執行 `sudo /etc/init.d/openwebui-ollama.sh bgpull` 在背景再下載一次，完成後自動換版。
- 若 `.conf` 裡自行設定過 `OLLAMA_IMAGE` 或 `WEBUI_IMAGE`，以你的設定為準，不會換版。
- 建置工具：`softprops/action-gh-release` 3.0.5。

## v2.3.0

- Open WebUI 升到 `v0.14.0`（`shared/images.lock` 換 digest）。上游標示含安全修正、建議盡快更新（細節待 CVE 公告）。新功能包括排程自動化、以 Python 程式一次呼叫多個工具、工具沙箱、子代理預設模型，大檔上傳也變快。
- **Open WebUI 這版有資料庫遷移，升級後不能退回 0.13.x。** 第一次啟動會跑 9 個遷移（自動化觸發器、待辦、團隊資料表等），API 金鑰改為只存雜湊，產生後只顯示一次，既有金鑰照常可用。要保留退路，請在升級前備份 Open WebUI 的資料目錄（`WEBUI_DATA_PATH`）。
- **0.14.0 的不相容變更**：工作區工具與函式的方法要改為 `async def`（相容的舊寫法載入時自動轉換，不行時錯誤訊息會指出要改哪個方法）；內建讀取器不再接受舊版 `.doc`、`.ppt`，請先另存為 `.docx`、`.pptx`，或改接支援舊格式的外部擷取器；工具輸出預設上限 100,000 字元（`TOOL_OUTPUT_MAX_CHARS=0` 可取消）；文件相關環境變數去掉 `RAG_` 前綴（舊名稱仍可用）；背景任務 API 由 `/api/v1/tasks` 改為 `/api/v1/system_model`；webhook 事件名稱改名（例如 `auth.login` 改為 `auth.logged_in`）；移除 Her 主題。
- Ollama 升到 `0.40.21`。這段期間與 Linux 相關的變更：Gemma 4 的圖片預算與工具呼叫調整、OpenAI 相容 completion 端點修正、`ollama show` 支援多個授權、新增 Medgemma 2 與 Qwen4-35B-A3B；llama.cpp 隨之更新。映像仍含 `cuda_v12`。0.40.22 是預先發行版，未採用。
- 升級時會在背景下載兩個新映像，舊版繼續服務，下載完成後兩個容器各重建一次；模型與聊天資料保留。在 QuTS hero h6.1.0、CPU 不支援 AVX、裝有 NVIDIA 顯示卡的 NAS 上由 v2.2.0 實測升級：映像已預拉時，容器在 36 秒內重建，Open WebUI 約 2 分半後完成 9 個遷移並啟動；既有的 4 個聊天、12 則訊息全數保留；Ollama 認到顯示卡（cuda_v12、驅動 12.9），生成為 100% GPU。
- ghcr.io 對單一連線限速，這次 Open WebUI 映像約 1.04 GB 的那一層反覆中斷、拉不下來。背景下載最多嘗試 3 次，都失敗時舊版照常服務；之後可執行 `sudo /etc/init.d/openwebui-ollama.sh bgpull` 在背景再下載一次，完成後自動換版。
- 兩個新映像各約 5 GB，加上舊版映像，Container Station 的磁碟空間可能不足，拉取時會出現 `no space left on device`。升級前請確認有足夠空間，並可移除不再使用的舊映像。
- 若 `.conf` 裡自行設定過 `OLLAMA_IMAGE` 或 `WEBUI_IMAGE`，以你的設定為準，不會換版。

## v2.2.0

- Open WebUI 升到 `v0.13.5`（`shared/images.lock` 換 digest）。上游 0.13.0、0.13.1、0.13.5 都標示含安全修正、建議盡快更新（細節待 CVE 公告）。與 NAS 使用情境相關的修正：0.13.2 修正以 HTTP 從區網位址開啟時聊天畫面一直轉圈（`crypto.randomUUID is not a function`）；0.13.4 修正 Ollama 的 OpenAI 相容工具呼叫回 400。
- **Open WebUI 這版有資料庫遷移，升級後不能退回 0.12.x。** 0.13.0 與 0.13.1 調整資料表；0.13.5 把所有聊天紀錄改為逐則訊息儲存，新舊格式互不相容。轉換在第一次啟動時分批進行，中斷後會接續。要保留退路，請在升級前備份 Open WebUI 的資料目錄（`WEBUI_DATA_PATH`）。
- **0.13.1 改變了幾個預設值**：使用原生函式呼叫（預設）時，上傳的附檔不再自動放進對話，改由模型以檔案工具讀取；不支援工具呼叫的模型會看不到附檔，要在模型的 Capabilities 開啟「Preload files」。`RAG_TOP_K` 與 `RAG_TOP_K_RERANKER` 由 3 改為 10、`CHUNK_SIZE` 由 1000 改為 1024（自行存過的值不受影響；新的切塊大小只套用到之後處理的檔案，既有知識庫要重建索引）。側邊對話改存成一般聊天。
- Ollama 升到 `0.40.19`。這段期間與 Linux 相關的變更：OpenAI 相容端點不再把 `temperature`、`top_p` 固定為 1.0，改用模型本身的預設值；沒有模型時 `/v1/models` 回空陣列而非 `null`；關閉 thinking 時改用模型最低的推理等級；llama.cpp 隨之更新。映像仍含 `cuda_v12`。
- 升級時會在背景下載兩個新映像，舊版繼續服務，下載完成後兩個容器各重建一次；模型與聊天資料保留。在 QuTS hero h6.1.0、CPU 不支援 AVX、裝有 NVIDIA 顯示卡的 NAS 上由 v2.1.1 實測升級：映像已預拉時網頁中斷 134 秒，期間 Open WebUI 跑完 10 個資料庫遷移，既有的 4 個聊天、12 則訊息全數轉為新格式；Ollama 認到顯示卡（cuda_v12、驅動 12.9），生成為 100% GPU。
- ghcr.io 對單一連線限速，Open WebUI 映像中約 1.15 GB 的那一層可能反覆中斷、拉取很久。背景下載最多嘗試 3 次，都失敗時舊版照常服務；之後可執行 `sudo /etc/init.d/openwebui-ollama.sh bgpull` 在背景再下載一次，完成後自動換版。
- 兩個新映像各約 5 GB，加上舊版映像，Container Station 的磁碟空間可能不足，拉取時會出現 `no space left on device`。升級前請確認有足夠空間，並可移除不再使用的舊映像。
- 若 `.conf` 裡自行設定過 `OLLAMA_IMAGE` 或 `WEBUI_IMAGE`，以你的設定為準，不會換版。
- 建置工具：`softprops/action-gh-release` 3.0.4。

## v2.1.1

- Open WebUI 升到 `v0.12.5`（`shared/images.lock` 換 digest）。上游 0.12.4 與 0.12.5 都標示含安全修正、建議盡快更新（細節待 CVE 公告）。**0.12.4 起映像改為 Debian 13 上的 Python 3.12**（原為 Debian 12、Python 3.11），若在容器內以 pip 安裝過自訂函式或工具的套件，需改用支援 3.12 的版本。與 Ollama 相關的修正：Playground 的 Controls（如 Temperature、Seed）現在會送到 Ollama 模型；嵌入模型的查詢與內容前綴可在「管理員設定 > 文件」設定。
- Ollama 升到 `0.40.13`。這段期間與 Linux 相關的變更：OpenAI 相容 Responses 與 Anthropic Messages 的串流在生成失敗時回報錯誤而非靜默結束、切換有無 thinking 的模型時續談不再失敗；新增 Flint、Nemotron 3.5 Bolt、d3、LFM3 等模型支援；llama.cpp 隨之更新。映像仍含 `cuda_v12`。
- 升級時會在背景下載兩個新映像，舊版繼續服務，下載完成後兩個容器各重建一次；模型與聊天資料保留。從 v2.1.0 升級沒有資料庫遷移。在 QuTS hero h6.1 Beta、CPU 不支援 AVX、裝有 NVIDIA 顯示卡的 NAS 上實測：映像已預拉時網頁中斷 167 秒；Ollama 認到顯示卡（cuda_v12、驅動 12.9），生成為 100% GPU。
- 兩個新映像各約 5 GB，加上舊版映像，Container Station 的磁碟空間可能不足，拉取時會出現 `no space left on device`。升級前請確認有足夠空間，並可移除不再使用的舊映像。
- 若 `.conf` 裡自行設定過 `OLLAMA_IMAGE` 或 `WEBUI_IMAGE`，以你的設定為準，不會換版。

## v2.1.0

- Open WebUI 升到 `v0.12.3`（`shared/images.lock` 換 digest）。0.12 系列新增即時語音通話、可帶附屬檔案與版本紀錄的工作區技能、頻道訊息佇列；與 Ollama 相關的修正：原生函式呼叫在工具結果之後保留模型的系統提示、API 送來的 `max_tokens` 會限制 Ollama 的回覆長度、Ollama 連線的自訂標頭與驗證套用到所有請求、因長度上限截斷的回覆回報 `length`。上游標示含安全與存取控制修正，建議盡快更新。
- **Open WebUI 這版有資料庫遷移，升級後不能直接退回 0.11.x。** 第一次啟動會自動遷移；要保留退路，請在升級前備份 Open WebUI 的資料目錄（`WEBUI_DATA_PATH`）。
- Ollama 升到 `0.40.6`。0.40.2 起，舊版下載的模型在第一次執行時會於背景升級為 llama.cpp 格式，並暫時保留原檔作為退版備份，所以模型佔用的空間會暫時增加；上游表示之後的版本會自動清除這些備份，也可依 Ollama 0.40.2 的發行說明手動刪除（刪除後若退回 0.40 以前的版本，需要重新下載模型）。其他與 Linux 相關的變更：`ollama run --ask` 可直接使用決策模型、支援 Nemotron 3.5 與 q2_0 格式、推論時重用已驗證的 manifest 與已載入的模型、llama.cpp 隨之更新。
- 升級時會在背景下載兩個新映像，舊版繼續服務，下載完成後兩個容器各重建一次；模型與聊天資料保留。
- 若 `.conf` 裡自行設定過 `OLLAMA_IMAGE` 或 `WEBUI_IMAGE`，以你的設定為準，不會換版。
- **修正開機時可能跑到 QTS 的系統 Docker。** 開機時 Container Station 的 docker 指令檔已在、卻還不能執行，先前的版本會退而使用 `system-docker`，那是 QTS 自己的 daemon（AI 服務中心、LLM Core 等都在上面），而且開機時已經能回應。結果套件在那裡建狀態頁、開始重新下載數 GB 的映像，原本的容器直到另一個背景工作接手前都沒有啟動（QuTS hero h6.1 Beta 上實際發生，開機後約 16 分鐘才恢復）。現在只使用 Container Station 的 docker，找不到時就繼續等待。若你的 NAS 曾發生過，可用 `system-docker ps -a` 檢查是否留有 `owui-frontend-landing`。
- 安裝後移除安裝目錄的群組與其他人寫入權限。QTS 的 gid 0 是 administrators 群組，以 umask 002 建置的套件會讓所有管理者帳號都能修改以 root 執行的腳本；GitHub Release 的建置不受影響。
- 建置工具：`actions/upload-artifact` 7.0.2。
- `tests/lifecycle.sh` 加入不使用 `system-docker` 的情境，共 100 項。

## v2.0.5

- Ollama 升到 `0.40.0`（`shared/images.lock` 換 digest）。這版的重點是 Apple Silicon 改走 MLX，對 NAS 上的 Linux 與 NVIDIA 執行環境沒有影響。與 Linux 相關的變更：OpenAI 相容端點的工具結果改為保留在同一則訊息中（空結果以空陣列傳送、含圖片的結果保留圖片位置，不再插入 `[img]` 標記）；新增多模態 embeddings；embed 端點在請求過大時改回 413 而非 400；llama.cpp 隨之更新。
- 升級時會在背景下載新映像，只重建 Ollama 容器；Open WebUI、模型與聊天資料不受影響。Open WebUI 仍為 v0.11.4。
- 若 `.conf` 裡自行設定過 `OLLAMA_IMAGE`，以你的設定為準，不會換版。

## v2.0.4

- **修正升級時狀態頁可能搶走網頁埠。** 安裝後的背景下載若因 Container Station 忙於安裝而晚幾秒才執行，會剛好遇上舊容器被暫停、App Center 正要重新啟動它的空檔，看到 Open WebUI 沒在執行就開了狀態頁。2.0.3 在 NAS 上實際發生過：這次 Open WebUI 早約 0.1 秒拿到埠，狀態頁自行退出；若順序相反，App 會停機到新映像下載完。現在只要舊容器還在，背景下載就不開狀態頁，交給隨後的啟動讓舊版繼續服務。首次安裝（沒有舊容器）照舊顯示狀態頁。
- 映像鎖定不變（Ollama 0.35.1、Open WebUI v0.11.4），從 2.0.3 升級不會下載也不會重建容器。
- `tests/lifecycle.sh` 的升級情境加入這個順序，共 99 項。

## v2.0.3

- Ollama 升到 `0.35.1`（`shared/images.lock` 換 digest）。這段期間上游修正了從 HuggingFace 拉取模型失敗、模型很多時間歇出現 "model not found"，thinking 模型的結構化輸出改為單趟完成；`/api/show` 會回報模型的 thinking 選項；新增 `/v1/systemone` 決策模型（Nimble、Tev1、Clef），這類模型只標記為 `decision`，不會出現在聊天模型清單；帶已棄用的 `typical_p` 參數改為記錄警告而非失敗；llama.cpp 隨之更新。
- 升級時會在背景下載新映像，只重建 Ollama 容器；Open WebUI、模型與聊天資料不受影響。
- 若 `.conf` 裡自行設定過 `OLLAMA_IMAGE`，以你的設定為準，不會換版。
- 建置工具更新：GitHub Actions 換到改用 Node 24 的大版本（checkout v7、upload-artifact v7、attest-build-provenance v4、action-gh-release v3），本機建置映像改用 Ubuntu 26.04。套件內容與先前的建置相同。

## v2.0.2

- **升級時不再停機等下載。** 換了鎖定版本後，既有容器先以舊版繼續服務，背景下載新映像完成後才替換；下載失敗時維持舊版，記錄寫警告，App Center 仍顯示執行中。先前的版本會先停掉容器、改由狀態頁佔住網頁埠，若下載很慢（v0.11.4 發佈初期 ghcr 只有約 80 KB/s）就會長時間停機。
- 從 v2.0.1 升級時若舊的背景下載仍在進行，新版會等它結束後接手，完成後照常替換容器。
- 狀態頁新增「執行中，背景下載更新」狀態；`PULL_RETRY_DELAY` 可調整下載重試間隔（預設 30 秒）。
- `tests/lifecycle.sh` 新增下載失敗與接手舊下載的情境，共 95 項。

## v2.0.1

- Open WebUI 升到 `v0.11.4`（`shared/images.lock` 換 digest）。上游這版含安全修正：透過身分提供者登入失敗時不再把憑證寫進日誌、登出會中斷該帳號所有連線、terminal 權限每 10 秒重查、Mermaid 與 SVG 預覽不再跟隨跨來源參照。
- 升級時會在背景下載新映像，只重建 Open WebUI 容器；Ollama、模型與聊天資料不受影響。
- 若 `.conf` 裡自行設定過 `WEBUI_IMAGE`，以你的設定為準，不會換版。

## v2.0.0

遷回 [qpkg-template](https://github.com/ivanusto/qpkg-template) v0.2.1 的骨架。服務腳本從 785 行的單檔拆成 App 層 `shared/openwebui-ollama.sh` 與範本核心 `shared/lib/qpkg-core.sh`。`QPKG_NAME` 不變，App Center 原地升級。

升級時請注意：

- **映像改為以 digest 鎖定**：`ollama/ollama:0.34.2` 與 `ghcr.io/open-webui/open-webui:v0.11.3`，記錄在 `shared/images.lock`。1.0.x 追的是 `latest` 與 `main`，之後 `update` 不再自動換到最新版；`update --check` 可比對上游是否有新版。
- **第一次啟動會在背景下載新映像，然後兩個容器各重建一次。** 設定指紋的算法與 1.0.x 不同，核心會判定設定已變更。下載期間網頁埠顯示狀態頁，模型與聊天資料不受影響。
- 設定檔保留。`WEBUI_PORT` 仍有效（新鍵名 `WEB_PORT`），`WEBUI_SECRET_KEY` 沿用，網路名稱維持 `owui-net`，停止逾時維持 60 秒。

新功能：

- `ENABLE_OLLAMA=false`：不下載、不建立本機 Ollama 容器，推論全部交給 `OLLAMA_BASE_URLS` 指定的其他機器。
- `OLLAMA_BASE_URLS` 成為獨立設定鍵（原本要寫在 `WEBUI_EXTRA_ARGS`）。本機 Ollama 開著時會接在清單最後當備援。Open WebUI 只在首次啟動時讀取這些位址，之後以其資料庫為準。
- 供應鏈：Release 附 `SHA256SUMS`、`images.lock`、`NOTICE.md` 與 build provenance attestation；CI 的 Actions 與 QDK 釘 commit SHA，建置用的 Ubuntu 與 shellcheck image 釘 digest；tag 必須與 `QPKG_VER` 一致。
- `tests/lifecycle.sh`：兩容器生命週期測試，涵蓋 `ENABLE_OLLAMA` 開關、`OLLAMA_BASE_URLS`、GPU 自我修復與 CPU 退回（以假的 docker 模擬）、以及從 v1.0.8 原地升級，共 84 項。
- `NOTICE.md`：上游授權（Ollama 為 MIT，Open WebUI 為 Open WebUI License）與商標。

GPU 行為不變：自動偵測、開機時 runtime 晚註冊的自我修復、`auto` 模式失敗退回 CPU。差別在名稱衝突與埠衝突改由核心先處理，不可能再被誤判為 GPU 啟動失敗。

## v1.0.8

- 安裝後 `chown -R 0:0` 安裝目錄；移除通用的 repo zip release workflow。

## v1.0.7 以前

見 [Releases](https://github.com/ivanusto/open-webui-ollama-qpkg/releases)。
