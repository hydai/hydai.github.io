---
title: 從 RSA 2048 到 Ed25519 + YubiKey：GPG 金鑰搬家全紀錄
date: 2026-12-14 14:00:00
image: /images/gpg-yubikey-migration.jpg
tags:
- GPG
- GnuPG
- OpenPGP
- YubiKey
- SSH
- macOS
- Security
- PQC
categories:
- Note
---

## 前言

我的舊 GPG 金鑰是 2018 年產生的 RSA 2048。主鑰同時負責認證與簽章（`[SC]`），私鑰直接放在每天在用的筆電上，還複製了好幾份，每台正在服役的電腦上都有一份，加上之前偷懶，想說要定時更新有效期限的簽章用子鑰，就把它改成永不過期的糟糕設定。在這次的加密演算法被說有攻破疑慮的前提下，才來仔細審視，這幾個設定幾乎每一項都跟現在的最佳實務反著來 (/ω＼)

焦慮是驅動我改變想法的主因，之前都覺得 GPG Key 會動就好，反正安全性短時間內無庸置疑，直到 AI 引爆了恐慌，加上連 NSA 也說該遷移到 PQC 的演算法了，剛好就作為動力來更換鑰匙吧！

| 來源                        | 節錄                                                                                |
| ------------------------- | --------------------------------------------------------------------------------- |
| NIST SP 800-57 / 800-131A | RSA 2048 約等於 112-bit 安全強度，2030 年後不再允許                                             |
| NIST IR 8547（2024 草案）     | 112-bit 的 RSA / ECC 在 2030 年後列為過時；所有易受量子攻擊的演算法（RSA、ECDSA、EdDSA、ECDH）在 2035 年後不再允許 |
| NSA CNSA 2.0              | 最終要求 ML-KEM-1024（加密）與 ML-DSA-87（簽章）；上一代 CNSA 1.0 要求 RSA ≥ 3072 或 P-384            |

從上述來源可看見，RSA 2048 確實是該換了。

本文將涵蓋：

1. 有哪些演算法可選，以及為什麼最後我選了 Ed25519。
2. GPG 金鑰的結構、最佳實務，以及 YubiKey 怎麼跟 GPG 串在一起。
3. 從 MacGPG2 換到 Homebrew GnuPG 的前置作業。
4. 從產生金鑰、備份、寫入 YubiKey 到發布的完整流程。
5. 在不能插 YubiKey 的遠端伺服器上簽 commit 與 `git push`。
6. PIN 與觸碰確認的使用體驗，以及一路上踩到的坑。
7. 後續維護與後量子密碼學的評估。

我的環境如下：

- macOS 26（Apple Silicon）
- GnuPG 2.5.x（Homebrew）
- YubiKey 5C NFC（韌體 5.7）
- Ubuntu 26.04 伺服器（GnuPG 2.4、OpenSSH 10）

為了避免有洩露各種資訊與方便大家辨識，文中所有指紋、序號、Email、主機名稱都換成了佔位符：`<FPR>` 是新金鑰指紋、`<OLD_FPR>` 是舊金鑰指紋、`<UID>` 是伺服器上的使用者 UID，Email 則用 `you@example.com` 這類範例位址，請自行換成你的值。

## 演算法怎麼選

### 選項排排站

讓我們歡迎下列的候選人來參加 2026 海帶國 GPG 市的總選舉，讓我們依序介紹參加政見發表會的候選人們：

| 候選人                         | 傳統安全強度    | 抗量子    | 相容性 | 備註                          |
| --------------------------- | --------- | ------ | --- | --------------------------- |
| RSA 3072/4096               | ≥128 bit  | ✗      | 最佳  | 金鑰與簽章都大、慢                   |
| NIST P-384                  | 192 bit   | ✗      | 好   | CNSA 1.0 指定；ECDSA 依賴良好的隨機數  |
| Ed25519 + Cv25519           | \~128 bit | ✗      | 極佳  | GitHub、YubiKey 5（≥5.2.3）都支援 |
| Ed448 + Cv448               | \~224 bit | ✗      | 中   | YubiKey 不支援                 |
| Kyber/ML-KEM + X25519（混合加密） | 抗量子       | ✓（僅加密） | 低   | GnuPG 2.5+；YubiKey 不支援      |
| ML-DSA 簽章                   | 抗量子       | ✓      | 幾乎無 | 主流工具尚未普及                    |

從上面的政見（我是說特色來說），由於我買了太多 YubiKey（之前 OpenAI x YubiKey 合作的優惠活動），也不想再把私鑰放在電腦裡裸奔，於是有個重要的篩選條件是需要 YubiKey 能夠支援。

因此，第一回合就把抗量子演算法都送下去了QQ
Ed448 + Cv448 、Kyber/ML-KEM + X25519、ML-DSA 簽章 (=ﾟωﾟ)ﾉOUT

那剩下的選擇就是 RSA 3072/4096、NIST P-384、Ed25519 + Cv25519 三腳督的場合。可惜我看到 RSA 3072/4096 有「大」又「慢」的缺點，私心就把它排除在外。

### 那選 Ed25519 還是 P-384？

因為我對加密演算法不夠熟悉，以下是與 AI 模型(Fable 5.2, GPT-6.3-Astra, Gemini 4 Carbon)一起討論出來的部分，如有錯誤歡迎指正：

在安全性上，以我主要拿來登入 SSH 伺服器，簽署 git commit 的場景下，兩者都有足夠的安全性，不會馬上被破解，差別如下：

- ECDSA（P-384）每次簽章都需要一個隨機 nonce，只要重複或可預測就會洩漏私鑰，PS3 和某些比特幣錢包都栽在這裡。
- Ed25519 是確定性簽章，設計上就避開了這類犯錯的可能性，也較容易寫出常數時間的實作。
- P-384 的優勢是符合 FIPS / CNSA 1.0。但如果沒有被要求一定要符合 CNSA 1.0 的限制，沒必要特別選他。
- NIST 在 FIPS 186-5（2023）已經正式核准 EdDSA。
- 兩者對量子攻擊一樣脆弱，所以「P-384 比較安全」這句話在量子威脅下並不成立。

### 量子威脅到底威脅了什麼？

其實我以前真的沒注意過簽章與加密到底受到哪些量子威脅，GPG Key 不是有 Sign 就好？直到 AI 公司說啊哈，可能有破解風險以後，才去研究差異在哪裡。

實際上量子電腦不是萬能，也不是說每種用途破解了都有巨大的損失。實際上根據用途，簽章與加密受到的影響並不相同。

若簽章被攻破，攻擊者能偽造簽章。因此 git commit 這類需要驗證的東西可信度就下降，但我們也知道短期內還不至於被攻破，等到足夠強大的量子電腦做出來，屆時大家也都遷移到抗量子的簽章，風險不算大。

但加密的問題則是「現在收集、以後解密」（Harvest Now, Decrypt Later），攻擊者可以在此時此刻把密文全部錄下來，像時光寶盒一樣，在未來的某一日，量子電腦足夠強大的時候，就可以揭開秘密，偷看裡面的內容。風險有多大，取決於資料的保密層級與需要保密多久。因此，這類的遷移有時程上的急迫性。

### 在 2026 年的今天，GPG 可以用 Cyber 子鑰了嗎？

由於 PQC 演算法的普及度不夠高，此處只是做了個實驗，檢查 GnuPG 支援的情況，以下是召喚我們的 Opus 5.5 來實際測試一下：

```bash
export GNUPGHOME=$(mktemp -d) # 拋棄式的 GNUPGHOME，不會碰到日常的 ~/.gnupg
gpg --batch --pinentry-mode loopback --passphrase '' \
    --quick-gen-key "Test <t@example.com>" ed25519 cert,sign never
gpg ... --quick-add-key <FPR> cv25519 encr never
gpg ... --quick-add-key <FPR> ky768_cv25519 encr never
gpg --export <FPR> | gpg --list-packets | grep -A1 '^:public' # 查看每把鑰匙的封包版本
```

結果：

- ed25519 主鑰：v4 封包
- cv25519 子鑰：v4 封包
- ky768\_cv25519 子鑰：v5 封包

觀察到的幾件事：

- Kyber 子鑰會以 v5 封包的形式加進 v4 金鑰裡。GitHub 文件列出的支援演算法只包含 RSA、ElGamal、DSA、ECDH、ECDSA、EdDSA ，沒看到有寫上  Kyber，能不能接受還是未知數。
- `--quick-gen-key ... pqc` 的預設組合是 brainpoolP384r1 主鑰加 ky768\_bp256 子鑰。
- YubiKey 不支援 Kyber，這把子鑰只能放在硬碟上。
- GnuPG（LibrePGP）與 RFC 9580 陣營（Sequoia、OpenPGP.js 等）的 PQC 方案目前不互通。

因此，實測也讓我感受到 PQC 演算法還差一點就可用。

### 結論：由 Ed25519 / Cv25519 凍蒜

綜如上述，所以這次的 OpenPGP 遷移決定使用 Ed25519 / Cv25519，先把子鑰的有效期設定到 2028。
我相信屆時抗量子演算法的實作應該已經普及了，相約兩年後再遷移一次。

## 那些我沒搞懂的 GPG 金鑰結構

說來也好笑，之所以我的 GPG Key 是那麼混亂的設定，其實就是在沒有 AI 的時代，GPG 相關的文章與教學實在過於艱澀難懂，我總是在一知半解下糊裡糊塗地就設定好，也不曾去理解細節。
剛好趁著費伯(fable)老師有餘力，請他跟我解釋結構。

### 主鑰與子鑰

我們常說的「一把 GPG key」，其實是一整個金鑰組：

```
主鑰 [C] Certify      ＝ 身分本身；指紋由主鑰計算而來
  ├─ 子鑰 [S] Sign         git commit / tag / release 簽章
  ├─ 子鑰 [E] Encrypt      別人加密給你、pass 等工具
  └─ 子鑰 [A] Authenticate 當作 SSH 金鑰
```

每一把外洩的後果與換掉的成本都不一樣：

| 金鑰   | 外洩後果            | 換掉的成本             |
| ---- | --------------- | ----------------- |
| 主鑰   | 身分被冒用、可自行新增子鑰   | 整個身分重建            |
| 簽章子鑰 | 可偽造簽章           | 撤銷並換一把，身分不變       |
| 加密子鑰 | 過去加密給你的資料都可能被解開 | 換掉後舊的私鑰仍要保留以解密舊資料 |
| 驗證子鑰 | 可冒用你登入 SSH      | 撤銷並換一把            |

簽章用的是 EdDSA，加密用的則是 ECDH，兩者是不同的演算法，所以金鑰會是 `ed25519` 加上 `cv25519` 兩種。

我也是此刻才知道，原來這些 Key 都不盡相同。

### 密斯歐斯(mythos)老師給的最佳實務清單

我列出了這次遷移想達成的目標：安全、安全、還是他喵的安全。

密斯歐斯老師就給了我以下建議，如果有相關領域的專家願意分享不同做法，我也樂意遵守。

1. 主鑰只做 `[C]`，平時都用子鑰。
2. 主鑰離線保存（兩份加密備份、放在不同地點），日常的電腦上只有子鑰或 stub。
3. 子鑰放進硬體金鑰(YubiKey)。
4. 子鑰設 1–2 年效期，到期前延長。效期是保險，不是輪替。
5. 主鑰也設效期，例如 5 年。
6. 撤銷憑證另外保存。
7. 私鑰密碼要夠強，而且不要存進系統鑰匙圈。
8. UID 只放還在用的 Email。
9. 發布到 keys.openpgp.org 與 GitHub，可以再加上 WKD。
10. 事先想好「遺失時怎麼辦」。

關於遺失的部分，是我跟密斯歐斯老師討論最久的：

- 筆電遺失：私鑰在 YubiKey 裡，影響小。
- 一把 YubiKey 遺失：PIN 錯 3 次就會鎖住；暫時改用備援的 YubiKey，再視情況判斷是否有外洩風險。
- 若子鑰外洩：取出主鑰 \> 撤銷子鑰 \> 產生新子鑰 \> 發布。
- 若主鑰外洩：整組蛋雕，用撤銷憑證作廢，重建身分。
- 忘記主鑰密碼：整組蛋雕，一樣用撤銷憑證作廢，身份重來槍。

## YubiKey 怎麼跟 GPG 串在一起

### YubiKey 裡到底有什麼？

我在研究 GPG Key 能夠塞進 YubiKey 之前，我都以為它只能當成 PassKey 使用，加上 1password 也支援了 PassKey，因此 YubiKey 被我塵封很久，我手上有多年前買的兩把 5C NFC，與近期蕭貪買的兩套優惠組（5C NFC+5C NANO）。

我原先的認知是放了 PassKey 以後，如果要改成 GPG Key 就得洗掉，這樣出門要帶很多把就覺得特別煩躁，結果問了 AI 才知道其實 YubiKey 一把不只有一種功能，裡面包山包海，是好幾個彼此獨立的應用集合體：

```
YubiKey 5
 ├─ FIDO2 / WebAuthn（Passkey）
 ├─ U2F
 ├─ OTP
 ├─ OATH（TOTP）
 ├─ PIV
 └─ OpenPGP   ← 本文使用
```

所以設定 OpenPGP 不會影響既有的 Passkey 或 MFA，讓我終於可以放心動手。

### OpenPGP 應用的三個槽位

```
Signature slot      ← [S]
Encryption slot     ← [E]
Authentication slot ← [A]
```

剛好對應三把不同用途子鑰。主鑰則不放進 YubiKey。

### 簽一個 commit 時發生了什麼

過去，我以為簽章、加密、認證都是同一把 Key，於是問了密斯歐斯老師以後才驚覺完全不是這麼一回事。

讓我們先從 `git commit -S` 來說，整條路徑是這樣的：

```
git commit -S
  → gpg → gpg-agent → scdaemon → USB(CCID) → YubiKey
       ├─ pinentry 詢問 PIN
       ├─ （依觸碰設定）閃燈等待觸碰
       └─ 卡片內部完成簽章
  ← 只回傳簽章結果
```

而且卡片只回傳簽章結果，私鑰永遠不會離開 YubiKey。

### 要記住的兩組 PIN

OpenPGP 應用有兩組 PIN，出廠值都是固定的，因此初始化的第一件事就是改掉它們：

| PIN       | 出廠值      | 用途           | 錯 3 次                   |
| --------- | -------- | ------------ | ----------------------- |
| User PIN  | 123456   | 簽章 / 解密 / 驗證 | 鎖住，需 Admin PIN 解鎖       |
| Admin PIN | 12345678 | 寫入金鑰、修改設定    | OpenPGP 應用永久鎖死，只能 reset |

### 幾個要注意的限制

- 後續在把金鑰寫入的操作中，`keytocard` 是單向的，金鑰寫進去就拿不出來，一定要先備份再寫入。
- 在卡片內直接產生金鑰雖然方便，但無法備份，也無法複製到第二把卡，因此下面的操作裡我都是在外面產生好金鑰以後才寫入。
- 本次採用的 Ed25519/Cv25519 需要韌體 \>= 5.2.3，而 YubiKey 的韌體是不能升級，操作前要先確認版本。
- 不支援 Ed448 與 Kyber。

### 多把 YubiKey：同一組子鑰，不同的觸碰設定

我最後決定所有 YubiKey 都放同一組子鑰。原因是寄件者加密時只會選一把加密子鑰，如果每把 YubiKey 的加密子鑰都不同，到時我就得先玩猜猜我是誰的遊戲才能解開。

要做到這件事，我選擇先產好金鑰組以後，從同一個備份還原出 `GNUPGHOME`，再呼叫 `keytocard` 來寫入。

至於為什麼會提到觸碰設定，是因為我最初傻傻地，想說每次 git commit 簽章一定要按下那個觸碰才能簽名，但在 AI agent 的時代，我第一次啟動的時候，一共有 88 個 commits 要 sign，直接按到手抽筋，於是決定根據外型來分配觸碰模式：

| 外型               | 適合用途               | 觸碰設定            |
| ---------------- | ------------------ | --------------- |
| Nano（插上後幾乎與孔位齊平） | 固定插在信任的桌機          | `desk`：sig=off  |
| Keychain / NFC   | 隨身攜帶、插在其他電腦、手機 NFC | `mobile`：sig=on |
| 任一型號             | 放在其他地點的異地備援        | `mobile`        |

觸碰設定是「每把 YubiKey 各自」的，所以同一組子鑰可以在不同的卡上有不同的策略。

#### 放在錢包裡的那一把（給我手機用的）

錢包裡那把我用 `mobile`（`sig=on enc=cached aut=cached`）：每次簽章都要觸碰，解密與 SSH 驗證則會短暫快取觸碰確認。

P.S. 如果手機使用情境只需要 FIDO2、不用 OpenPGP，可以只關閉 NFC 上的 OpenPGP，保留 USB 上的 OpenPGP 和 NFC 上的 FIDO2：

```bash
ykman --device <SERIAL> config nfc --disable OPENPGP # 只關閉 NFC 介面上的 OpenPGP
ykman --device <SERIAL> info   # 核對 USB 與 NFC 兩欄
```


### 在電腦上用的那幾把

每台電腦只需要三樣東西：公鑰、ownertrust，以及執行一次 `gpg --card-status`（建立指向卡片的 stub）。不需要複製任何私鑰。

## 前置作業：從 MacGPG2 換到 Homebrew GnuPG

我原本用的是 GPG Suite 附帶的 MacGPG2 2.2.x，已經停止維護了，趁這次一起換掉。題外話，如果不是這次遷移，MacGPG2 其實一直都能簽章 git commit，導致我完全不知道這套已經不維護了，只能說命大，沒遇到出大事的意外(/ω＼)

### 移除 MacGPG2 會不會把金鑰弄丟？

這個是我原先最大的擔憂，很怕跟加密貨幣錢包一樣，移除錢包順便把我金鑰也砍了。研究了一下發現不會。畢竟金鑰放在 `~/.gnupg`，跟 `/usr/local/MacGPG2` 是分開的，但為了避免風險，我還是有作備份以後才開始移除工作。

P.S. 因為 MacGPG2 的 pinentry 可能把私鑰的密碼存在 macOS 鑰匙圈（他有個 checkbox），我有特別去檢查還記不記得這組，避免到時候舊的 GPG Key 是真的蛋雕不能用。

### 搬家步驟

```bash
# 1. 備份
gpgconf --kill gpg-agent
cp -a ~/.gnupg ~/gnupg-backup-$(date +%F)
gpg --export-secret-keys --armor <OLD_FPR> > old-secret.asc
gpg --export-ownertrust > ownertrust.txt

# 2. 確認記得密碼（清掉鑰匙圈中的 GnuPG 項目後）
gpgconf --kill gpg-agent
echo test | gpg --clearsign >/dev/null && echo OK

# 3. 若舊金鑰沒有撤銷憑證（~/.gnupg/openpgp-revocs.d/ 不存在），現在補一份
gpg --output old-revoke.asc --generate-revocation <OLD_FPR>

# 4. 安裝新版
brew install gnupg pinentry-mac
echo "pinentry-program $(brew --prefix)/bin/pinentry-mac" >> ~/.gnupg/gpg-agent.conf
/usr/local/MacGPG2/bin/gpgconf --kill all
gpgconf --kill all

# 5. 用官方 Uninstaller 移除 GPG Suite（或手動移除 /usr/local/MacGPG2、
#    /etc/paths.d/MacGPG2、LaunchAgents/org.gpgtools.* 等）
```

### pinentry-mac 是什麼、安全嗎

跟使用者問密碼並非 gpg-agent 的工作，他會去呼叫 pinentry 程式來請你輸入密碼。`pinentry-mac` 是 macOS 原生對話框的版本，在 IDE 或 GUI 的 git 工具中簽章時一定要有它。

但最大的風險是輸入密碼的對話框上有「Save in Keychain」勾選框，萬一勾下去，等於把私鑰的密碼送到 macOS 鑰匙圈裡，只要壞人知道登入 mac 的密碼就能一次偷走。
因此想少輸入幾次密碼的話，應該改用 gpg-agent 的快取設定（`default-cache-ttl` / `max-cache-ttl`），千萬不要貪圖方便就把密碼存進去。

## 遷移流程總覽

整個遷移被分成八個階段：

| 階段  | 內容                                | 環境               |
| --- | --------------------------------- | ---------------- |
| 0   | 初始化 YubiKey（reset、改 PIN）          | Mac              |
| 1   | 在 RAM disk 產生新金鑰                  | Mac（RAM disk）    |
| 2   | 匯出備份、加密打包、驗證可解密                   | 同上               |
| 3   | 從備份還原 → `keytocard` → 設定觸碰 → 測試   | 同上，每把 YubiKey 一次 |
| 4   | 卸載 RAM disk，主鑰只存在於離線備份            | —                |
| 5   | 每台電腦：匯入公鑰、設定 git、SSH              | 每台               |
| 6   | 舊鑰簽新鑰、轉換聲明、發布到 keyserver / GitHub | Mac              |
| 7   | 過渡期結束後撤銷舊鑰                        | 需要時              |

為了少打幾個指令，每個階段我都請密斯歐斯老師幫我產生腳本（`yubikey-init.sh`、`gen-key.sh`、`to-card.sh`、`touch-policy.sh`、`card-info.sh`），並分成 dry-run 與 check 模式，以下的內容也都在拋棄式環境中驗證過，請放心使用（嗎？），算了，我不敢保證，請各位自己找 AI 多檢查幾次保平安(＞人＜;)

## 各階段說明

### 階段 0：初始化 YubiKey

```bash
gpgconf --kill scdaemon                    # 釋放卡片
ykman openpgp reset                        # 只清 OpenPGP，不影響 FIDO2 / PIV
ykman openpgp access change-pin            # 123456 → 新 PIN
ykman openpgp access change-admin-pin      # 12345678 → 新 Admin PIN
```

要注意的是，不要在這個階段設定觸碰確認，因為 `keytocard` 會把它重設成 Off，詳見踩坑大全的「`keytocard` 會重設觸碰確認」。

腳本另外加了幾個保護：

- 偵測到多於一把 YubiKey 就中止。（因為我手殘砍錯把過）
- 卡片上已經有金鑰時，必須手動輸入 `DELETE` 才會 reset。（因為我眼殘 reset 錯把過）
- 自動關閉會獨佔卡片的 Yubico Authenticator。（當初卡超久想說為什麼無法正確抓到 YubiKey……）

### 階段 1：在 RAM disk 產生金鑰

主要是我不想私鑰被 Time Machine 與 Spotlight 掃到，所以特別使用 RAM disk？。

在 macOS 上建立 RAM disk：

```bash
DEV=$(hdiutil attach -nomount ram://1048576 | awk '{print $1}')   # 512MB
diskutil erasevolume APFS gpgtmp "$DEV"
touch /Volumes/gpgtmp/.metadata_never_index # 不讓 Spotlight 建立索引
export GNUPGHOME=/Volumes/gpgtmp/gnupg
mkdir -p "$GNUPGHOME" && chmod 700 "$GNUPGHOME"
```

Linux 的話可以改用 `/dev/shm`。

接著準備 `gpg.conf`。

這裡撞牆了幾次，後來避開 AEAD 以後才成功，詳情請看踩坑大全的「GnuPG 2.5 預設宣告 AEAD (OCB)」：

```
keyid-format long
with-fingerprint
with-subkey-fingerprint
default-preference-list SHA512 SHA384 SHA256 AES256 AES192 AES ZLIB BZIP2 ZIP Uncompressed
personal-cipher-preferences AES256 AES192 AES
personal-digest-preferences SHA512 SHA384 SHA256
cert-digest-algo SHA512
s2k-digest-algo SHA512
s2k-cipher-algo AES256
```

然後產生金鑰：

```bash
gpg --quick-gen-key "Your Name (nick) <you@example.com>" ed25519 cert 5y # 主鑰只做 [C]，5 年效期
gpg --quick-add-uid <FPR> "Your Name (nick) <you@another.example>"
gpg --quick-set-primary-uid <FPR> "Your Name (nick) <you@example.com>"
gpg --quick-add-key <FPR> ed25519 sign 2y # [S] 簽章子鑰
gpg --quick-add-key <FPR> cv25519 encr 2y # [E] 加密子鑰
gpg --quick-add-key <FPR> ed25519 auth 2y # [A] 驗證子鑰
```

UID 的格式是 `Name (comment) <email>`。我把暱稱放在 comment。

腳本最後會用 `--with-colons` 做一次結構檢查：主鑰是 Ed25519 而且只有 `c`、三把子鑰的演算法與用途正確、UID 數量正確，以及匯出的封包中不含 `pref-aead`。

### 階段 2：備份

```bash
gpg --armor --export-secret-keys    <FPR> > secret-all.asc
gpg --armor --export-secret-subkeys <FPR> > secret-subkeys.asc
gpg --armor --export                <FPR> > public.asc
gpg --export-ssh-key                <FPR> > ssh.pub
cp "$GNUPGHOME/openpgp-revocs.d/<FPR>.rev" revoke.asc
tar -cf gnupg-home.tar gnupg          # 完整 GNUPGHOME，用來還原後寫入其他 YubiKey

# 用「另一組」備份密碼對稱加密，並強制實際解密一次驗證
tar -cf - backup-dir | gpg --no-symkey-cache --symmetric --cipher-algo AES256 \
    --s2k-digest-algo SHA512 --s2k-count 65011712 -o backup.tar.gpg
gpg --no-symkey-cache -d backup.tar.gpg | tar -tvf -
```

這裡有幾個設計上的考量：

- 用 `gpg -c` 而不是 APFS 或 LUKS 加密的隨身碟：我同時有 Mac 與 Linux，`.tar.gpg` 在哪裡都打得開。
- `--no-symkey-cache`：避免 agent 快取密碼，讓「驗證解密」這一步真的考驗到你輸入的密碼。
- 備份密碼存在密碼管理器，另外抄一份紙本；但備份檔本身不要放進同一個密碼管理器。
- 撤銷憑證，就算被偷也只是別人幫我廢棄金鑰，想一想就覺得放密碼管理器即可。
- 複製到兩個 USB 以後，用 `shasum -a 256` 比對。

### 階段 3：寫入 YubiKey

每把卡都從備份還原出一份全新的 `GNUPGHOME`，用完即刪：

```bash
./to-card.sh --preset mobile /Volumes/USB/backup.tar.gpg
```

腳本的流程如下：

1. 解密備份，還原到 RAM disk 或 tmpfs，確認三把子鑰的私鑰都在（不是 stub）。
2. 確認插著的剛好是一把、空白、PIN 剩 3/3 的 YubiKey。
3. 進入 `gpg --edit-key`，引導手動操作：

```
key 1 → keytocard → 1 (Signature)
key 1
key 2 → keytocard → 2 (Encryption)
key 2
key 3 → keytocard → 3 (Authentication)
save
```

4. 驗證：三把子鑰的 stub 都指向這張卡的序號；`--card-status --with-colons` 的 `fpr` 與子鑰指紋一致。
5. 寫入之後才設定觸碰確認。
6. 設定持卡人資訊（姓名、登入名、公鑰 URL）。
7. 實際跑一次簽章與加解密測試。
8. `EXIT` trap 會清除含有主鑰的暫存目錄。在 macOS 上，如果 RAM disk 是這次 `to-card.sh` 建立的，不論正常完成或因錯誤退出，都會嘗試自動卸載；如果原本就已經掛載，則留給使用者處理。

設定公鑰 URL 以後，新電腦可以直接 `gpg --card-edit` → `fetch` 取得公鑰：

```bash
gpg-connect-agent "scd setattr DISP-NAME Surname<<Given" /bye # 持卡人姓名
gpg-connect-agent "scd setattr LOGIN-DATA nick" /bye # 登入名
gpg-connect-agent "scd setattr PUBKEY-URL https://keys.openpgp.org/vks/v1/by-fingerprint/<FPR>" /bye # 公鑰 URL
```

### 階段 4：卸載 RAM disk

這一步是給產生金鑰時留下的 RAM disk 用的。如果只是追加一把 YubiKey，而且腳本已經顯示「已卸載 RAM disk」，就不必再手動卸載。

卸載之前，先用 USB 上的備份實際跑一次還原檢查（`DRYRUN=1 ./to-card.sh /Volumes/USB/backup.tar.gpg`），兩個 USB 都要測。確認沒問題再卸載：

```bash
GNUPGHOME=/Volumes/gpgtmp/gnupg gpgconf --kill all
hdiutil detach /Volumes/gpgtmp
```

之後要寫入其他 YubiKey，就從 USB 備份還原。

### 階段 5：設定日常使用的電腦

```bash
gpg --import public.asc
echo "<FPR>:6:" | gpg --import-ownertrust # 6 = ultimate
gpg --card-status >/dev/null # 建立指向卡片的 stub
gpg -K <FPR>
```

預期會看到：

```
sec#  ed25519 [C]     ← # = 本機沒有主鑰私鑰
ssb>  ed25519 [S]     ← > = 私鑰在卡片上
ssb>  cv25519 [E]
ssb>  ed25519 [A]
```

git 的設定只要一行：

```bash
git config --global user.signingkey <FPR>
```

SSH 則讓 gpg-agent 提供 ssh-agent 介面：

```bash
echo enable-ssh-support >> ~/.gnupg/gpg-agent.conf
gpgconf --kill gpg-agent
SSH_AUTH_SOCK=$(gpgconf --list-dirs agent-ssh-socket) ssh-add -L   # 應看到 cardno:...
```

如果 `SSH_AUTH_SOCK` 已經被其他工具接管（例如會管理 SSH 連線的終端工具），不要去改全域的環境變數，改在 `~/.ssh/config` 逐主機指定：

```
Host github.com
    IdentityAgent ~/.gnupg/S.gpg-agent.ssh
```

#### 第二台以後的電腦：寫成可重複執行的腳本

新電腦不需要備份 USB，只要插著已經寫入子鑰的 YubiKey 就好。我把上面的步驟寫成 `new-mac-setup.sh`，幾個設計重點：

- `--check` 模式只回報缺了什麼，不做任何修改；正式執行可以重複跑，已經完成的項目會略過。
- 偵測到 MacGPG2 或 GPG Suite 就停下來，提示要先遷移到新版本再說。
- 從 keys.openpgp.org 下載公鑰之後，先比對指紋再匯入。
- 子鑰指紋直接寫死在腳本中（反正是公開資訊），拿來比對卡片內容，不依賴本機是否已經有公鑰。
- 修改 `~/.ssh/config` 與 shell 設定之前先備份。
- `--no-test`：經由 SSH 遠端執行時，略過需要 PIN 的測試，原因請看踩坑大全的「經由 SSH 幫另一台 Mac 設定」。

### 階段 6：新舊金鑰銜接與發布

最後是讓大家知道「我換鑰匙了」：

```bash
# 舊鑰為新鑰背書
gpg -u <OLD_FPR> --quick-sign-key <FPR>

# 轉換聲明：同一份文件由新舊兩把金鑰簽署
gpg --clearsign -u <OLD_FPR> -u <FPR> key-transition.txt
gpg --verify key-transition.txt.asc        # 應有兩個 Good signature

# keys.openpgp.org（需逐一驗證 Email）
gpg --export <FPR> | curl -T - https://keys.openpgp.org

# keyserver.ubuntu.com（會保留第三方簽章，也就是舊鑰的背書）
gpg --keyserver hkps://keyserver.ubuntu.com --send-keys <FPR>

# GitHub
gh auth refresh -h github.com -s admin:public_key,admin:gpg_key
gh gpg-key add public.asc
gh ssh-key add ssh.pub --title "YubiKey GPG auth"
```

轉換聲明的內容建議包含：新舊指紋、舊鑰的失效日期、新鑰的取得方式，以及請曾經簽過舊鑰的人也簽一下新鑰。

另外，GitHub 上的舊 GPG 公鑰先不要刪，這樣舊 commit 的 Verified 狀態才不會出問題。（我就是那個刪了以後發現全部變成 Unverified 趕快加回去的笨蛋）

## 遠端伺服器：不插 YubiKey 也能簽章與 git push

因為有遠端的伺服器沒辦法插上實體 YubiKey。問了密斯歐斯老師以後，得到了透過轉送能力，就能夠使用本機的 YubiKey 在伺服器上操作簽章而不需要上傳任何私鑰。

| 需求             | 做法                                                 | 伺服器端需求                           |
| -------------- | -------------------------------------------------- | -------------------------------- |
| 從本機登入          | `authorized_keys` 加入驗證子鑰的 SSH 公鑰                   | 無                                |
| 在伺服器上 git push | SSH agent forwarding                               | 無                                |
| 在伺服器上簽 commit  | gpg-agent forwarding（`RemoteForward` extra socket） | 匯入公鑰；`StreamLocalBindUnlink yes` |

### 本機 `~/.ssh/config`：用獨立別名控制轉送

```
Host server1-gpg
    HostName server1.example.com
    User you
    ForwardAgent ~/.gnupg/S.gpg-agent.ssh
    RemoteForward /run/user/<UID>/gnupg/S.gpg-agent /Users/you/.gnupg/S.gpg-agent.extra
    ControlMaster no
    ControlPath none
```

這段設定有幾個重點：

- `ForwardAgent` 可以直接指定 socket 路徑（OpenSSH 8.2+），不依賴 `SSH_AUTH_SOCK`。實測下來有些小問題，請看踩坑大全的「`ForwardAgent <路徑>` 沒有轉送」。
- 轉送的是 extra socket（`S.gpg-agent.extra`），它是受限的 agent 介面，專門給遠端用。
- 遠端路徑要用 `gpgconf --list-dirs agent-socket` 在伺服器上查詢。
- 用獨立別名，而不是直接改 `Host server1`。我的終端工具(herdr)會 `Include ~/.ssh/config`，並以 `ControlPersist` 在背景長時間維持連線；如果直接在原本的主機設定上開轉送，agent 就會在我不知情的情況下長時間曝露。

### 伺服器端：`StreamLocalBindUnlink`

預設的 `sshd_config` 裡看不到這個選項（預設是 `no`），需要自己加。它的作用是：建立轉送 socket 之前，先刪掉同一路徑上的殘留檔案，可能是上次連線留下的，也可能是伺服器自己的 gpg-agent 建立的。沒有開的話會看到：

```
Warning: remote port forwarding failed for listen path ...
```

全域開啟：

```bash
echo "StreamLocalBindUnlink yes" | sudo tee /etc/ssh/sshd_config.d/60-streamlocal.conf
sudo sshd -t && sudo sshd -T | grep -i streamlocalbindunlink # 檢查語法並確認生效
sudo systemctl reload ssh       # Ubuntu 的服務名是 ssh；保留現有連線，另開新連線測試
```

如果只想對特定使用者開啟：

```
Match User you
    StreamLocalBindUnlink yes
Match all
```

然後用 `sshd -T -C` 比對其他使用者的有效設定有沒有被改到：

```bash
sudo sshd -T -C user=someone,host=localhost,addr=127.0.0.1 > /tmp/before
# ...修改...
sudo sshd -T -C user=someone,host=localhost,addr=127.0.0.1 | diff /tmp/before -
```


### 伺服器端：停用自己的 gpg-agent 自動啟動

Ubuntu 的 systemd user units 會建立 gpg-agent 的 socket，跟轉送進來的 socket 搶同一個路徑，所以要把它關掉：

```bash
gpg --export <FPR> | ssh server1 'gpg --import'
ssh server1 "echo '<FPR>:6:' | gpg --import-ownertrust"
ssh server1 'gpgconf --kill gpg-agent; systemctl --user mask --now gpg-agent.service gpg-agent.socket gpg-agent-extra.socket gpg-agent-ssh.socket gpg-agent-browser.socket; gpgconf --create-socketdir'
ssh server1 'git config --global user.signingkey <FPR>'
```

這些設定只會影響自己的帳號。

### 測試

```bash
ssh server1-gpg
# 伺服器上：
ssh-add -L                    # cardno:...
ssh -T git@github.com
echo test | gpg --clearsign   # 本機跳出 PIN / 需觸碰
```

### 清理

- 刪除伺服器上舊金鑰的私鑰：`gpg --delete-secret-keys <OLD_FPR>`（保留公鑰）。
- 刪除 GitHub 上原本放在伺服器、專門用來 push 的 SSH 金鑰。
- 刪除伺服器上的 SSH 私鑰之前，先確認它是不是還用來連其他主機。

## 使用體驗：PIN、觸碰與「按到手痠」的問題

### 觸碰不能取代 PIN

PIN 證明的是「我知道」，觸碰證明的是「我在現場」，兩者是不同的東西。PIN 在 YubiKey 插上後第一次使用時輸入，卡片會記住，直到斷電或重設為止；觸碰則依 touch policy 決定多久要按一次。

PIN 的狀態在以下情況會遺失，需要重新輸入：

- 重開機、登出
- 拔插 YubiKey、部分睡眠喚醒
- `gpgconf --kill scdaemon` / `--kill all`
- 執行 `ykman`、Yubico Authenticator 等會切換 YubiKey 內部應用（applet）的程式
- 其他智慧卡驅動主動探測卡片

另外，請確認 `gpg --card-status` 中的 `Signature PIN` 是「not forced」，不然每次簽章都要輸入 PIN。

### 觸碰確認的選擇

| 值                        | 行為                       |
| ------------------------ | ------------------------ |
| `off`                    | 不需觸碰                     |
| `on`                     | 每次都要觸碰                   |
| `cached`                 | 觸碰後 15 秒內不用再觸碰           |
| `fixed` / `cached-fixed` | 同上，但之後無法再修改，只能 reset，不建議 |

我一開始設成 sig=`on`、enc/aut=`cached`。結果在可信任的桌機上大量簽章時非常痛苦：YubiKey 等待觸碰時只會閃燈，螢幕上沒有任何提示，超過大約 15 秒就逾時失敗，有時候連 PIN 也要重輸。按到手快斷掉 QQ

### 要不要多產一把「放在電腦上」的簽章子鑰？

本來想說如果不想按，這個懶人方案是否可以作為替代，最後想想不就是回到最初的起點，呆呆地放了私鑰在電腦上ＯＡＯ？

以下是分析的差異：

|         | 簽章改 `cached` / `off` | 多一把軟體子鑰                                 |
| ------- | -------------------- | --------------------------------------- |
| 私鑰可否被偷  | 否                    | 可以，惡意程式複製後可永久冒用                         |
| 被入侵的影響  | 僅在卡插著、PIN 已驗證期間      | 直到發現並撤銷                                 |
| 驗證者能否區分 | —                    | 不能區分是卡簽的還是軟體簽的，整組金鑰的安全性降到軟體子鑰的等級        |
| 其他電腦    | 無影響                  | gpg 預設挑最新的簽章子鑰，其他機器都要用 `<SUBKEY>!` 強制指定 |
| 操作成本    | 一行指令                 | 取出主鑰、重新發布                               |

所以最後選擇的解法就是上面提到的利用「觸碰設定是每把 YubiKey 各自的」這件事，依用途分 preset：

```bash
./touch-policy.sh --preset desk     # 固定插在信任桌機：sig=off enc=cached aut=cached
./touch-policy.sh --preset mobile   # 隨身攜帶：        sig=on  enc=cached aut=cached
```

desk 模式的代價：YubiKey 插著、PIN 也已經驗證的期間，本機上任何以你身分執行的程式都可以悄悄簽章。但私鑰仍然偷不走，拔卡就失效。所以離開座位記得鎖螢幕應該就安全了。


## 踩坑大全

一路上踩到的坑不少，逐一整理如下。

### `Sharing violation`：ykman 連不上 YubiKey

```
WARNING: Failed opening device
ERROR: Failed to connect to YubiKey.
... Sharing violation.
```

這是因為 Yubico Authenticator 開著的時候會獨佔智慧卡介面。設定期間先把它關掉，並且先執行 `gpgconf --kill scdaemon`。先前 `gpg --card-status` 出現的 `Operation not supported by device`，很可能也是同一個原因。

### `gpg --card-status` 的 UIF 顯示不可靠

`gpg --card-status` 的 `UIF setting` 只會顯示 on/off，連 `cached` 也會顯示成 `on`。要看真實的值，得直接問 scdaemon：

```bash
for i in 1 2 3; do gpg-connect-agent "scd getattr UIF-$i" /bye | head -1; done
# %00 = off, %01 = on, %02 = fixed, %03 = cached, %04 = cached-fixed
```

另外，`ykman openpgp info` 要等槽位裡有金鑰之後，才會顯示 touch policy。

### `keytocard` 會重設觸碰確認

出廠的 YubiKey 槽位屬性是 RSA2048。`keytocard` 寫入 ed25519/cv25519 時會更改這個屬性，而 YubiKey 會同時把該槽位的觸碰確認重設成 Off。

我原本在階段 0 就設好了觸碰確認，寫完金鑰才發現全部變回 `00`。修正方式：觸碰確認一律在 `keytocard` 之後設定，並且在腳本中讀回來驗證。

### `gpg --card-status` 的欄位格式不一致

```
Signature key ....: [none]
Encryption key....: [none]
Authentication key: [none]
```

仔細看會發現空格與點的數量各不相同。腳本解析時要用 `^$k ?\.*:`，或者乾脆改用 `--with-colons`。

### dirmngr：`Invalid argument`，連不上任何 keyserver

```
gpg: keyserver send failed: Invalid argument
```

`curl` 連得上，`gpg` 卻不行，連 `ks_fetch https://...` 都失敗。我逐一嘗試 dirmngr 的選項：

| 選項                     | 結果  |
| ---------------------- | --- |
| （預設）                   | ✗   |
| `--disable-ipv6`       | ✗   |
| `--standard-resolver`  | ✓   |
| `--recursive-resolver` | ✓   |

原因是 dirmngr 內建的 DNS 解析器在我的某台 macOS 上無法運作。修正方式：

```bash
echo standard-resolver >> ~/.gnupg/dirmngr.conf
gpgconf --kill dirmngr
```

log 裡大量出現的「載入憑證 `/etc/ssl/cert.pem` 時出錯：憑證已逾期」，只是系統 CA bundle 中的舊根憑證，跟這個問題無關，不用理它。

除錯時可以這樣開 log：

```bash
dirmngr --daemon --debug-level guru --log-file /tmp/dirmngr.log
gpg-connect-agent --dirmngr 'ks_fetch https://keys.openpgp.org/...' /bye
```

### GnuPG 2.5 預設宣告 AEAD (OCB)

GnuPG 2.5 新產生的金鑰預設會帶有：

```
pref-aead-algos: 2      (OCB)
features: 07
```

這代表其他 GnuPG 使用者加密給你時，可能會使用 LibrePGP 的 OCB 格式，而部分實作（例如手機上的 OpenPGP 應用、某些郵件客戶端）可能無法解密。解法是產生金鑰之前，先在 `gpg.conf` 設定不含 AEAD 的 `default-preference-list`，結果就會變成：

```
(無 pref-aead-algos)
features: 05
```

### keys.openpgp.org 不保存第三方簽章

舊鑰對新鑰的背書，在 keys.openpgp.org 上是看不到的，所以我另外上傳到 keyserver.ubuntu.com 來保留背書。另外，keys.openpgp.org 需要逐一點擊 Email 驗證信，驗證完成後，用 Email 查詢才會指向新金鑰。

### `--verify` 的「不是一份分離的簽章」警告

```
gpg: WARNING: not a detached signature; file 'x.txt' was NOT verified!
```

驗證 `x.txt.asc`（clearsign）時，如果同一個目錄有同名的 `x.txt`，gpg 會提醒你：它驗證的是 `.asc` 內嵌的內容，而不是旁邊那個檔案。內容一致的話可以忽略；想確認的話可以：

```bash
gpg -d x.txt.asc 2>/dev/null | diff - x.txt
```

### 舊金鑰沒有撤銷憑證

是的，我以前連撤銷憑證都沒產生，萬一哪天忘記密碼，就沒辦法撤銷舊金鑰了。請大家記得要趁遷移前、還能解鎖的時候補做一份。

### 兩個 scdaemon 搶同一張卡

寫入第二把 YubiKey 時，`keytocard` 成功了，但腳本在接下來的驗證步驟以結束碼 2 中斷，後面的觸碰設定、持卡人資訊、測試都沒有執行。第一把卡則完全沒遇到這個問題。

差別在於：寫第一把的時候，日常的 `~/.gnupg` 還不認得新金鑰；寫第二把的時候，`~/.gnupg` 裡已經有新金鑰的 stub，它自己的 scdaemon 可能會跑去存取插著的卡。

每個 `GNUPGHOME` 都有自己的 gpg-agent 與 scdaemon，所以寫卡流程中其實同時存在兩個 scdaemon：

- 暫存 `GNUPGHOME`（RAM disk 上還原的備份）的 scdaemon
- 日常 `~/.gnupg` 的 scdaemon

而 scdaemon 預設會獨佔卡片，只釋放其中一個是不夠的。修正後的腳本在每次存取卡片前，都會把兩邊都釋放掉：

```bash
gpgconf --kill scdaemon                                   # 目前的 GNUPGHOME
gpgconf --homedir "$HOME/.gnupg" --kill scdaemon          # 日常的 ~/.gnupg
```

並且改成讀不到卡時直接印出 gpg 的錯誤，而不是只留下一個結束碼：

```bash
CARD=$(gpg --card-status --with-colons 2>&1) || die "讀不到卡片：$CARD"
```

要說明的是，當時沒有保留完整的錯誤訊息，「`~/.gnupg` 的 scdaemon 搶卡」是根據兩次的差異推斷出來的原因。不過釋放兩邊的 scdaemon，無論如何都是正確的做法。

腳本中斷了也不必從頭來過：子鑰既然已經寫入，只要手動補上後續的步驟（`touch-policy.sh`、`card-info.sh`、測試）即可。補之前先用 `--card-status --with-colons` 的 `fpr` 比對子鑰指紋，確認寫入是完整的。

### 同一台電腦換插另一把 YubiKey

`gpg -K` 裡的 stub 會記錄卡片序號：

```
ssb>  ed25519 ... [S]
      Card serial no. = 0006 <SERIAL_A>
```

換插另一把（子鑰相同、序號不同）之後，gpg 可能會要求「請插入序號 \<SERIAL\_A\> 的卡片」。這時讓 gpg 重新讀取目前插著的卡即可：

```bash
gpg-connect-agent "scd serialno" "learn --force" /bye
gpg -K <FPR> | grep -i serial          # 應變成新卡的序號
```


### 經由 SSH 幫另一台 Mac 設定

遠端操作有幾個陷阱：

| 問題                | 說明                                                                                 | 做法                                                             |
| ----------------- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| pinentry-mac 無法顯示 | 從 SSH session 啟動的 gpg-agent，其 pinentry 不一定能在對方螢幕上開視窗                               | 遠端只做設定，結束時 `gpgconf --kill all`，簽章測試請使用者在本機終端機執行               |
| Homebrew 不在 PATH  | 新裝的 Homebrew 若沒在 `~/.zprofile` 加 `brew shellenv`，`gpg` 仍會找到舊的 `/usr/local/bin/gpg` | 加上 `eval "$(/opt/homebrew/bin/brew shellenv)"`；遠端執行用 `zsh -lc` |
| 嵌套引號              | `ssh host 'zsh -lc "..."'` 裡再包一層引號很容易出錯；zsh 還會把行首的 `==` 當成特殊展開（`= not found`）      | 寫成暫存腳本 `scp` 過去再執行                                             |
| `sudo`            | 需要密碼，無法非互動執行                                                                       | 移除 GPG Suite 之類的步驟由使用者在本機做                                     |

### `ForwardAgent <路徑>` 沒有轉送

`~/.ssh/config` 中的設定完全相同，從主要的 Mac 可以轉送 SSH agent，從 SSH session 裡的另一台 Mac 卻不行；但同一條連線的 gpg-agent `RemoteForward` 卻是成功的。

用 `ssh -vvv` 比對兩邊的輸出：

```
# 成功的一方
debug3: ssh_get_authentication_socket_path: path '...'
debug1: Requesting agent forwarding on channel 0 via auth-agent-req@openssh.com

# 失敗的一方：這兩行都沒有
```

實際測試的結果（OpenSSH 10.5，macOS）：

| `SSH_AUTH_SOCK` | 結果                                    |
| --------------- | ------------------------------------- |
| 未設定             | 不轉送                                   |
| 指向不存在的路徑        | 不轉送                                   |
| 指向連得上的 agent    | 轉送，而且轉送的是 `ForwardAgent` 指定的那個 socket |

也就是說，即使 `ForwardAgent` 指定了路徑，實際上還是會受到 `SSH_AUTH_SOCK` 是否可用的影響。一般在 macOS 的終端機裡，launchd 會自動設定可用的 `SSH_AUTH_SOCK`，所以平常不會遇到；但在 SSH session、cron、CI 這些沒有 agent 的環境就會中招。需要的時候可以這樣連：

```bash
SSH_AUTH_SOCK=$(gpgconf --list-dirs agent-ssh-socket) ssh server1-gpg
```

這是實測觀察到的行為，我沒有去追 OpenSSH 的原始碼確認判斷邏輯。

另外，兩台電腦用同一組 `RemoteForward` 設定連到同一台伺服器時，後連上的會把伺服器上的 socket 換成自己的（`StreamLocalBindUnlink`），所以同一時間只會有一台生效。
## 後續維護

| 時間         | 工作                                                                                    |
| ---------- | ------------------------------------------------------------------------------------- |
| 每 1–2 年    | 從離線備份還原主鑰，延長子鑰效期，重新發布公鑰；順便評估 PQC 支援進度                                                 |
| 過渡期結束      | 以 reason「superseded」撤銷舊金鑰並發布；處理舊的永不過期子鑰                                               |
| 新增電腦       | 安裝 gnupg + pinentry；匯入公鑰與 ownertrust；`gpg --card-status`；macOS 加上 `standard-resolver` |
| 新增 YubiKey | `yubikey-init.sh` → `to-card.sh --preset ... <backup>`                                |
| 每次更新子鑰前    | 依下一節「後量子密碼學」檢查 PQC 支援，再決定延期或換鑰；長期機密資料不等到換鑰才處理                                         |

延長效期大概長這樣：

```bash
# 在 RAM disk 中從備份還原 GNUPGHOME 後
gpg --quick-set-expire <FPR> 2y '*' # 所有子鑰延長 2 年
gpg --export <FPR> | curl -T - https://keys.openpgp.org
gpg --keyserver hkps://keyserver.ubuntu.com --send-keys <FPR>
# 其他電腦：gpg --refresh-keys
```

## 那些密斯歐斯老師告訴我的後量子密碼學（Post-Quantum Cryptography）

這次最意外的發現是：YubiKey 裡放的還是 Ed25519，但我實測的五條 SSH 連線，都已經用上了混合式的後量子金鑰交換。要判斷哪些資料還有風險，得先分清楚每把金鑰保護的到底是什麼。

### 為什麼仍然選擇 Ed25519？

我日常最常做的事，是簽 Git commit 和登入伺服器。現有的 YubiKey 5 系列能在卡內完成這些操作，私鑰不必放到開發機或伺服器上。Ed25519 在傳統攻擊模型下仍有約 128 位元的安全強度，但它和負責加密的 Cv25519 一樣，都不抗量子攻擊。改選 P-384 或 RSA-4096 也解決不了這個問題。

### NSA CNSA 2.0 與 NIST 標準

NIST 已經標準化了用於金鑰封裝的 ML-KEM，以及用於數位簽章的 ML-DSA 和 SLH-DSA。它們解決的是不同的問題，不能拿 ML-KEM 來取代簽章。

NSA 的 CNSA 2.0 是針對美國國家安全系統的規範，金鑰建立與一般數位簽章分別選用 ML-KEM-1024 與 ML-DSA-87。下面實測的是 ML-KEM-768 的混合方案，所以不能據此宣稱符合 CNSA 2.0，也不能直接把政府系統的期限當成個人的換鑰期限。

### Shor 與 Grover 演算法的差別

在足夠大型的容錯量子電腦上，Shor 演算法能有效求解 RSA 所依賴的整數分解問題，以及傳統橢圓曲線密碼所依賴的離散對數問題。Grover 演算法則是加速無結構的搜尋；對理想化的 AES-256 金鑰搜尋而言，大約需要 2¹²⁸ 次量子查詢。這是理論上的查詢量，不是實際破解所需的時間。

### 現在收集、以後解密（Harvest Now, Decrypt Later）

假設今天寄出一份十年後仍須保密的文件，收件者使用的是 Cv25519。即使內文用 AES-256 加密，攻擊者只要保存完整的 OpenPGP 密文，未來仍有可能破解保護工作階段金鑰的那一層公鑰加密。日後換鑰、撤銷舊鑰，或重新加密自己手上的副本，都無法改變對方已經保存的那一份密文。

簽章的風險則不一樣：未來能偽造簽章的人，也能填入較早的日期。如果軟體的發行版本需要在多年後仍能驗證來源，就應該提前保存可信的時間戳記，或可獨立驗證的發布紀錄。

### YubiKey 能防禦量子攻擊嗎？

YubiKey 保護的是卡內的私鑰，PIN 和觸碰確認限制的是誰能使用它。但如果攻擊者能從公開金鑰推算出私鑰，就根本不需要接觸卡片。離線主鑰與硬體隔離仍然有價值，只是無法改變演算法的數學性質。

### SSH 身分驗證與金鑰交換是兩件事

| SSH 階段    | 解決的問題           | 這次確認的內容                                                |
| --------- | --------------- | ------------------------------------------------------ |
| 金鑰交換（KEX） | 雙方如何建立傳輸用的共享秘密？ | 五條連線都協商出混合式 KEX                                        |
| 主機驗證      | 連到的是預期的伺服器嗎？    | 未檢查主機簽章演算法                                             |
| 使用者驗證     | 登入者有權使用這個帳號嗎？   | GitHub 設定使用 YubiKey 的 Ed25519 `[A]`；KEX 輸出不能證明實際用了哪把鑰匙 |

### OpenSSH 的混合式金鑰交換

`mlkem768x25519-sha256` 會把 ML-KEM-768 和 X25519 各自產生的共享秘密，用 SHA-256 結合起來。設計目標是只要其中一種仍然安全，就能保護共享秘密。OpenSSH 9.9 加入了這個選項，10.0 把它列為預設首選；不過實際協商的結果，仍取決於雙方的版本與設定。

這能降低 SSH 流量被動錄下、日後再解密的風險，但不會讓透過 SSH 傳輸的 OpenPGP 檔案或 Git 簽章自動具備抗量子能力。

### 實測：逐段確認 SSH 協商結果

在伺服器上執行 `git push` 時，「工作站到伺服器」與「伺服器到 GitHub」是兩條獨立的 SSH 連線。即使驗證請求是透過 agent 轉送回工作站，第二段仍然由伺服器上的 SSH 用戶端自行協商。

以下用 `server-a`、`server-b` 代替實際的 SSH 別名。`ControlPath=none` 避免重用既有連線，`BatchMode=yes` 避免互動提示。執行前請先確認各端都已經信任正確的主機金鑰。

```bash
# 工作站 → GitHub
ssh -vv -T -o BatchMode=yes -o ControlPath=none git@github.com 2>&1 \
    | grep 'kex: algorithm:'

for host in server-a server-b; do
    echo "工作站 → $host"
    ssh -vv -o BatchMode=yes -o ControlPath=none "$host" true 2>&1 \
        | grep 'kex: algorithm:'

    echo "$host → GitHub"
    ssh -o BatchMode=yes -o ControlPath=none "$host" \
        'ssh -vv -T -o BatchMode=yes -o ControlPath=none git@github.com 2>&1' \
        | grep 'kex: algorithm:'
done
```

結果：

| 實測連線              | `debug1: kex: algorithm:` |
| ----------------- | ------------------------- |
| 工作站 → GitHub      | `mlkem768x25519-sha256`   |
| 工作站 → Server-A    | `mlkem768x25519-sha256`   |
| 工作站 → Server-B    | `mlkem768x25519-sha256`   |
| Server-A → GitHub | `mlkem768x25519-sha256`   |
| Server-B → GitHub | `mlkem768x25519-sha256`   |

這是當次協商的結果，不代表所有裝置或別名都是如此，`-gpg` 別名我也沒有另外實測。金鑰交換發生在使用者驗證之前，所以看到這行輸出不表示登入成功；如果沒有任何輸出，先拿掉 `grep` 看完整的錯誤訊息。

### AES-256 離線備份

前面「階段 2：備份」的 USB 備份用的是 `gpg --symmetric`，由一組獨立的密碼透過 S2K 導出 AES-256 金鑰，不依賴 Cv25519。這跟上面「現在收集、以後解密」提到的公鑰加密是兩回事。AES-256 仍有充足的安全餘裕，但弱密碼會讓攻擊者直接猜密碼，根本不必搜尋整個金鑰空間。

### OpenPGP 的相容性與信任鏈

前面 Kyber 子鑰的實測說明了為什麼要驗證整條工作流程：寄件端能不能選用新子鑰、收件端能不能解密、硬體能不能保存私鑰，以及公鑰發布平台能不能接受新格式。只要寄件端仍然選用舊的 Cv25519 子鑰，那封信就沒有獲得新的保護。

而且即使新增了加密子鑰，認證它的主鑰仍然是 Ed25519。要讓整條信任鏈都抗量子，還得規劃主鑰、簽章與身分驗證的轉換，並且在舊簽章仍然可信的時候發布新的指紋。

### 遷移時間表

| 時機              | 行動                                             |
| --------------- | ---------------------------------------------- |
| 現在              | 盤點長期機密資料，優先採用經審查的混合式加密方案，或在能安全分發金鑰的情境使用高熵對稱金鑰。 |
| 新增主機或調整 SSH 設定時 | 逐段重新驗證 KEX，不只看本機支援清單。                          |
| 每年與子鑰到期前半年      | 測試 GnuPG、硬體、收件端與發布平台的互通性，再決定延期、換子鑰或遷移主鑰。       |
| 更換信任根前          | 先發布可驗證的轉換聲明，更新各服務的信任設定，保留離線舊解密金鑰以讀取歷史資料。       |

## 結語

本文以 GnuPG 2.5.x、YubiKey 5（韌體 5.7）與 OpenSSH 10 為準，這些工具都還在持續更新，指令或預設值可能會改變，遇到不一樣的行為時，請以 `--help` 與官方文件為準。

至於後量子密碼學，這次只是把 Ed25519 當作過渡方案，等工具鏈與硬體跟上之後，還有下一次遷移在等著。希望這篇紀錄，能讓同樣想換掉老金鑰的人少踩幾個坑。

謝謝大家的收看(=ﾟωﾟ)ﾉ

## Reference

- [OpenSSH — Post-Quantum Cryptography][1]
- [NIST FIPS 203 — ML-KEM][2]
- [NIST FIPS 204 — ML-DSA][3]
- [NIST FIPS 205 — SLH-DSA][4]
- NIST SP 800-57 Part 1 Rev. 5 — Recommendation for Key Management
- NIST SP 800-131A Rev. 2 — Transitioning the Use of Cryptographic Algorithms and Key Lengths
- NIST IR 8547 (Initial Public Draft) — Transition to Post-Quantum Cryptography Standards
- NIST FIPS 186-5 — Digital Signature Standard（納入 EdDSA）
- NSA — Commercial National Security Algorithm Suite 2.0
- RFC 9580 — OpenPGP
- draft-ietf-openpgp-pqc — Post-Quantum Cryptography in OpenPGP
- GitHub Docs — Checking for existing GPG keys（支援的演算法清單）
- Yubico — OpenPGP / YubiKey Manager (ykman) 文件
- OpenSSH `sshd_config(5)` — `StreamLocalBindUnlink`、`StreamLocalBindMask`、`Match`
- GnuPG 文件 — Agent Forwarding、`dirmngr` 選項


[1]:	https://www.openssh.com/pq.html
[2]:	https://csrc.nist.gov/pubs/fips/203/final
[3]:	https://csrc.nist.gov/pubs/fips/204/final
[4]:	https://csrc.nist.gov/pubs/fips/205/final