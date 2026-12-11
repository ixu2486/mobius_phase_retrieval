# RetryIX 授權強化草案｜Owner 審閱紀錄

2026-12-12｜PROPOSED / 未生效 / 未修改 GitHub

## 基線與新增內容
以 2026-05-05 commit `102027fbd142ce260dd1a0dcdf3c0c781cc73ec6` 的 LICENSE（blob `e9b80b1f34181184aece1a8b28624de7a9550c12`）為基礎。保留非商業研究免費、商業使用書面授權、公私有架構分界；將原資訊性聲明改為完整候選條款。新版不追溯變更舊版合法授權。未核實所有歷史版本、權利鏈或專利申請。不要將本包當成已生效的條款。

## 逐條中文摘要
1. 定義：明確界定受授權作品、改作、非商業研究、商業使用、AI 系統。非營利機構為商業產品進行研究也可能屬商業用途；一般學術薪資、學費及公共補助本身不構成商業用途。
2. 許可：非商業研究可閱讀、重製、執行及修改；合理通知及依法成立的接受為前提。並非 OSI 開源授權。
3. 商用：企業內部、試用、產品研發、雲端、AI 推論／模型服務等須事前書面許可；不得透過關係企業或學術合作規避。
4. 研究誠信：保留原作者與版本，揭露實質依賴，區分原創、修改和獨立研究；禁止故意或罔顧真實地虛假宣稱獨立發現、偽造來源或不實發明人。相似不等於取用；允許批評及獨立重現。
5. 再散布：非商業改作可散布但不得移除標示或以 MIT 等條款擴張上游權利；下游直接取得原授權。不得把自己獨立作品與上游受保護表達混同。
6. AI：預訓練、微調、蒸餾、合成訓練資料、回饋與能力優化另需事前書面授權（非商業也一樣，法定例外除外）。允許不回流訓練的隔離式非商業推論、SDK 除錯、專案內必要索引。商業部署仍受第3條限制。保留依法可保留的 TDM 權利。
7. 私有技術：明確不授予專利、商標或營業秘密權利；私有 Runtime、MemoryKernel、VirtualPIM、PIM、SPD/EEPROM 等需另行許可。機密資料使用應另外簽 NDA，並採實際隔離措施。
8. 稽核：提議重大研究發布或改作散布後保留合理來源紀錄3年；有具體疑慮才可要求必要說明，不能擅查所有權重、私人資料或機密系統。重大違規停止、通知、依法隔離與處理；不得妨害證據保存。
9. 違約：重大違約終止；非故意且可補正的首次違約提議30日補正期。合法救濟由法律或另約決定，不預設侵權成立或任意沒收權重。
10. 免責與商標：依法限定免責，不構成效能或安全保證；允許適當引用品牌名。
11. 優先順序、舊版、法定例外：簽署合約在其範圍內優先；第三方授權及平台既有條款不被單方面覆寫。未經 Owner 確認，不指定專屬法院、準據法或賠償金額。

## 必須由 Owner 與律師確認的選項
- 確認 Ice Xu / RetryIX 是否為全部權利的實際持有人、法律主體、授權簽署人與正式信箱。檢查貢獻者、第三方依賴及歷史授權。
- 決定是否批准非商業 AI 模型訓練也需另約；是否允許商業研究者純學術用途；3年紀錄期和30日補正期均為本草案的建議值，尚未獲批准。
- 確認專利是否已申請、非商業試驗是否需另給有限專利授權、準據法與管轄法院。公開文件不應新增未公開核心算法。
- GitHub 公開儲存庫已有平台及服務內觀看／fork 權限；服務條款另有具條件的商業 AI 自動存取互惠規則。逐項確認平台權利及例外，不可假設新 LICENSE 優先於既有平台授權。
- 台灣著作權法第10-1條及美國 17 USC 102(b)：著作權保護表達，不獨占數學發現、思想或方法本身。署名與研究誠信、專利、營業秘密、契約各有不同成立要件。
- EU DSM 指令 2019/790 第4(3)條可依法保留 TDM 權利；第3條及其他強制例外仍可能適用。JSON 為自訂權利聲明，不是公認通用規範，無法保證爬蟲遵從或法律效果。若自有網域，可再評估適當機器可讀訊號與存取控制。
- GitHub `LICENSE` 不會自動成為 ChatGPT、Codex 或其他服務的私人對話資料處理合約；平台資料控管、退訓請求與另簽 NDA/DPA/AI-use agreement 是獨立措施。
- 對已公開材料及舊版授權，不聲稱可追溯禁止；保留原始 commit、簽署新版 tag、獨立時間戳與發布證據。Git 雜湊證明內容一致性，不單獨證明創作或公開時間。

## 合併方式（僅在批准後）
保留原始 Git 歷史。先核對現行 LICENSE_SUMMARY.md 的完整 DS-MCTI 邊界章節（本次取得的末段不完整，勿直接覆蓋）；將其原文保留或獨立連結至原有 DS_MCTI_PUBLIC_BOUNDARY.md。以新版草案替換 LICENSE 和經完整核對的摘要。新增 AI_USAGE_NOTICE.md / AI_RIGHTS_RESERVATION.json；將 README_LICENSE_SECTION.md 的內容合併至原 README（不要覆蓋原 README）。移除各文件的草案狀態，標明實際生效日期，再確認 Cargo.toml 的 license-file 指向 LICENSE；本包不需更動 SDK 原始碼。JSON 狀態也需更新。建議使用簽署 commit/tag 及獨立時間戳。

## 核對來源
- https://github.com/ixu2486/mobius_phase_retrieval/blob/102027fbd142ce260dd1a0dcdf3c0c781cc73ec6/LICENSE
- https://github.com/ixu2486/mobius_phase_retrieval/blob/main/docs/ARCHITECTURE_BOUNDARY.md
- https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=J0070017
- https://uscode.house.gov/us/usc/119-118/t17/s102/
- https://docs.github.com/en/site-policy/github-terms/github-terms-of-service
- https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository
- https://eur-lex.europa.eu/legal-content/EN/ALL/?uri=CELEX%3A32019L0790
- https://www.tipo.gov.tw/en/tipo2/394-2558.html

本包為研究授權草案，非律師出具之法律意見。沒有任何證據在此認定特定公司已取用或侵犯 RetryIX 技術。
