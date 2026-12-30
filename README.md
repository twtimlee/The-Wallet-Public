# The Wallet

記帳、台股投資、薪資條和退休規劃放在同一個 App。支援 Android 和 iPhone，也可以透過區域網路和 Windows、Ubuntu 或 macOS 電腦同步。

它會從你確認過的收支學習分類習慣，提前找出未來 **30 天**可能扣款不足的帳戶，還能用你的持股模擬 **1,000 條退休資產路徑**。這些運算都在自己的裝置上完成。

這個頁面只介紹功能。完整版 App 已經可以使用，程式碼和安裝檔沒有公開，有興趣的話可以[聯絡我](https://github.com/twtimlee/The-Wallet-Public/issues/new)。

![The Wallet 的總覽、記帳與規劃畫面](https://raw.githubusercontent.com/twtimlee/The-Wallet-Public/images/preview.png)

<sub>所有畫面中的帳戶、金額和持股都是示範資料。</sub>

## 同樣是中午花 25 元，該記午餐還是飲料？

如果你剛記完午餐，接著又付了 25 元，The Wallet 會參考你平常在這個時段買什麼、這個金額常用在哪個分類，以及午餐後通常買什麼。它會回頭檢查哪個線索過去猜得最準，再調整下一次的建議。你換了工作、改了作息，舊習慣的影響也會逐漸減弱。

## 從這個月的扣款，到退休後的生活費

<table>
<tr>
<td width="33%" valign="top"><img src="https://raw.githubusercontent.com/twtimlee/The-Wallet-Public/images/cash.png" alt="月底結餘範圍與 12 月 23 日的現金缺口"></td>
<td width="33%" valign="top"><img src="https://raw.githubusercontent.com/twtimlee/The-Wallet-Public/images/risk.png" alt="投資組合的風險貢獻與持股相關係數"></td>
<td width="33%" valign="top"><img src="https://raw.githubusercontent.com/twtimlee/The-Wallet-Public/images/mix.png" alt="退休情境中比較目前持股與低波動配置"></td>
</tr>
<tr>
<td valign="top"><b>月底有結餘，扣款日卻不夠？</b><br>這份帳本月底預估剩 13,421 元，但逐日核對各帳戶後，發現 23 日現金會差 1,310 元。</td>
<td valign="top"><b>哪一檔最影響你的風險？</b><br>示範組合裡，0050 占持股市值的 65.2%，卻貢獻了整體波動的 70.4%。</td>
<td valign="top"><b>換個持股比例會怎樣？</b><br>維持相同的預期報酬和收支，試算另一組權重，比較年化波動與退休期間每年都夠用的模擬占比。</td>
</tr>
</table>

<details>
<summary><b>這些數字怎麼算？</b></summary>

- **分類會自己校準。** 用最近 60 筆符合條件的紀錄回測時間、金額、消費順序等五種線索，以貝葉斯更新調整權重。遇到異常高額的支出，會用中位數絕對偏差和孤立森林（Isolation Forest）協助核對。
- **月底預測會回頭驗算。** 比較歷史消費與當月花費速度，納入星期、發薪日前後和去年同期的差異。累積足夠資料後，還會用過去的預測誤差算出參考範圍。連動交割戶也會檢查目前與未來 30 天的缺口，依成交日、已登記收支和排定扣款試算。
- **持股比重和風險貢獻分開算。** 用共同交易日的報酬率計算各檔持股與整體組合的共變異數。匯入 ETF 成分後，還能找出不同基金重複持有的股票。
- **退休試算會改變漲跌順序。** 蒙地卡羅模擬在歷史資料充足時，從持股報酬抽取連續 21 個交易日的片段，依弱、中、強三種市況的轉換機率接續抽樣。低波動配置則在限制調整幅度下搜尋歷史波動較小的權重，不會修改實際持股。

模擬結果取決於資料和假設。全期無缺口的比例只描述這批模擬，無法保證未來的結果。

</details>

## 記帳、投資與規劃

<table>
<tr>
<td width="33%" valign="top"><b>記帳</b><br>金額可以直接打算式，分類點一下就好。房租、訂閱這類固定扣款會自動記，也會估算月底剩多少。出國可以開一趟旅行，直接記外幣，看總花費和每天平均。</td>
<td width="33%" valign="top"><b>收支分析</b><br>每月、每年的收入和支出並排比較，點進分類可以看到每一筆。</td>
<td width="33%" valign="top"><b>LINE Pay 自動記帳</b><br>Android 讀取付款通知，iOS 27 可試用捷徑轉交付款。開啟記帳頁即可核對分類。</td>
</tr>
<tr>
<td valign="top"><img src="https://raw.githubusercontent.com/twtimlee/The-Wallet-Public/images/entry.png" alt="記一筆的畫面"></td>
<td valign="top"><img src="https://raw.githubusercontent.com/twtimlee/The-Wallet-Public/images/analysis.png" alt="收支分析的畫面"></td>
<td valign="top"><img src="https://raw.githubusercontent.com/twtimlee/The-Wallet-Public/images/linepay.png" alt="LINE Pay 待確認的畫面"></td>
</tr>
<tr>
<td width="33%" valign="top"><b>投資與配息</b><br>匯入券商成交明細，查看持股損益和預估配息，也可以用月曆看每天賺賠。股息確認入帳後才算進現金。</td>
<td width="33%" valign="top"><b>K 線</b><br>15 分到月 K，可以開技術指標、畫線。</td>
<td width="33%" valign="top"><b>退休規劃</b><br>依你記下的收入、花費和持股，逐年試算退休前後的資產。</td>
</tr>
<tr>
<td valign="top"><img src="https://raw.githubusercontent.com/twtimlee/The-Wallet-Public/images/invest.png" alt="投資頁顯示應收股息、預估實收與發放日"></td>
<td valign="top"><img src="https://raw.githubusercontent.com/twtimlee/The-Wallet-Public/images/stock.png" alt="K 線圖的畫面"></td>
<td valign="top"><img src="https://raw.githubusercontent.com/twtimlee/The-Wallet-Public/images/plan.png" alt="退休規劃的畫面"></td>
</tr>
</table>

另外也可以記錄每個月的薪資條（本薪、加班費、勞健保扣款等每一項）。

帳本只存在你自己的手機和電腦，不會上傳到任何雲端。

## 電腦版

電腦版支援 Windows、Ubuntu 和 macOS，有完整的看盤工具，可以和手機同步。手機也可以單獨使用。

![電腦版的財務總覽](https://raw.githubusercontent.com/twtimlee/The-Wallet-Public/images/desktop.png)

## 聯絡

對完整版有興趣，或想問功能怎麼運作，可以[開一則 Issue](https://github.com/twtimlee/The-Wallet-Public/issues/new)（需要 GitHub 帳號）。Issue 的內容所有人都看得到，請不要寫個人資料。

---

計算結果僅供參考，不構成投資建議。
