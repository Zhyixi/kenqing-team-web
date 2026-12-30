# AI內容揭露草稿

整理日期：2026-12-28。依恢復後的立體呈現整理，尚未送出Steamworks，不代表平台審查通過或素材權利清查已完成。

## 目前玩家會看到／聽到的內容

2026-12-29 恢復的立體台灣地圖使用先前以 Gemini 預生成的地圖底圖，搭配既有深度、光影圖和程式視差。地圖原始產製紀錄保留，本次未新增生成呼叫。

主線使用本機既有的立體渲染角色、卡牌素材與採用的角色動作。多個通用職業重用原虛構群眾圖，鴨鴨助理及支持者亦有明列的重用來源；不是每個角色或卡牌各有獨立新原畫。招式卡以既有角色／道具程式組合。黑熊等影射角色的對應仍依既有設計，不新增真人映射。

開場恢復既有立體影片及原旁白／配樂；原片包含早期預生成AI視覺與音軌。正常播放影片，原片截格僅供暖機、跳轉或缺片備援，不能揭露成整段純程式創作。影片播放器固定靜音，原 intro.ogg 為唯一可聽音軌。戰鬥掠風、接觸、踏步等短音效由程式合成，既有CC0音效及字型另附來源。

這次僅本機去背、裁切、調色、合成與顯示shader，新增生成呼叫／付費呼叫均為0。這不會把沿用的AI素材變成非AI內容。現行採用依 assets/volume/catalog.json 與 volume-provenance-index.json 為準；退回的墨線版本及生成紀錄保留為歷史，不算現行採用成果。精細武術仍有待補項目，不能以缺少逐格的通用位移算完成。

## 建議揭露文字

部分角色、卡牌素材、台灣地圖底圖、採用的角色動作及開場視聽內容，於開發階段使用生成式AI預先製作，並經檢視及本機程式處理。部分角色與卡圖重用或合成既有素材。戰鬥短音效另由程式合成。遊戲執行期間不連接生成式AI服務即時生成內容。

Suggested English draft:

Some character and card artwork, the Taiwan map background, adopted character animations, and opening audiovisual content were pre-generated using generative AI during development and processed locally. Some artwork is reused or composited from existing assets. Short combat effects are synthesized in code. No generative AI service is used during gameplay.

## 出貨核對

問卷應依最終封包的玩家視聽內容與既有來源紀錄填寫；不能因本次沒有生成就宣稱整個遊戲無AI。原媒體與衍生圖各自保留SHA256，不把衍生內容宣稱為位元組未變的原檔，也不據此保證第三方權利。先前墨線版草稿留存在本機research的before_restore記錄。

來源詳見 Volume-RESTORED-SOURCES.md；Higgsfield-INK-SOURCE.md 是退回版本的歷史。正式上架仍需依當時平台問卷、素材權利與內容審查核對。
