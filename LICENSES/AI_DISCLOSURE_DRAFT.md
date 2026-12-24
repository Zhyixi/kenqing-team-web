# AI內容揭露草稿

整理日期：2026-12-24。依目前主線實際採用清單整理，尚未代填或送出Steamworks，不代表平台審查通過。

## 目前主線的素材

- 明亮墨線版有12張原始PNG，合計56個設計槽。現行採用20種角色原畫及34種AI招式插畫，共54種AI插畫；舊側身名嘴格由新增的斜前方名嘴替換，生成的空頭支票格含假文字而改用1張獨立自製SVG，兩個未採槽仍保存在來源原檔。肖像裁切及衍生卡重用不重算獨立原畫。
- 目前採用黑熊、蔥鴨、志工阿姨、里長伯、鴨鴨助理、刺蝟酸民、記者、講師與水滴九種look的40格攻擊；另11種原畫look尚缺採用動作，退回稿不算完成。不能宣稱20/20角色均完成精細武術。
- 圖片依實際job回報為Seedream 5.5。兩主角及里長伯影片依保存job回報為Seedance 2.5；請求值auto不作型號證據。志工阿姨替代動作使用另一次免費Motion Control，記錄型號為hf_mult_motion_control，並非所有影片都來自同一模型。
- 主線開場已改為79秒的**程式墨線分鏡**（scripts/ink_story.gd），重用已採用的AI角色原畫及黑熊動作；不再播放舊公仔影片。聲音沿用assets/audio/intro.ogg：抽出並重用原有Gemini旁白／Lyria配樂，這批沒有新生成音樂或旁白。
- 新增掠風、接觸、踏步三種短戰鬥音效由scripts/combat_audio.gd程式合成，沒有新生成式AI音效。既有CC0錄音與早期合成提示音另外保留來源記錄。
- 入口另有獨立程式SVG票箱圖示，沒有外部素材或新增媒體生成請求，不增加54種AI卡圖。首次亮色版build1224-0835仍用先前引擎圖示；新圖示與啟動背景／公開標題已於build1224-0842發布，來源見Program-UI-SOURCES.md。
- 記者與講師使用本機原創程式低踢示範、水滴使用原創短掌示範，作影片生成的動作靈感。示範影片本身不是AI生成或玩家素材；九段採用角色動畫仍屬預生成AI內容。這不是精準Motion Control，公開來源包只附示範原MP4及私有程式／metadata的hash，不公開程式原碼。水滴按實際左手低拳獨立採用，不捏造為依原提示右拳精準轉移。

完整採用依assets/ink/catalog.json、專案research/art-refresh-2026-12-24/的asset_ledger.json／motion_ledger.json與素材總表為準。舊Higgsfield公仔樁腳試驗與退回動畫只是歷史紀錄，不能算目前採用成果。

## 建議揭露文字

本遊戲部分角色、卡牌插畫與角色動作於開發階段使用生成式AI預先製作，並經檢視及程式處理。開場使用程式繪製的分鏡，包含已採用的角色美術，旁白與配樂沿用早期預生成音軌。本批新增戰鬥短音效由程式合成。遊戲執行期間不連接生成式AI服務即時生成內容。

Suggested English draft:

Some character and card illustrations and character attack animations were pre-generated using generative AI during development and processed for the game. The opening uses a code-rendered storyboard with adopted character artwork and previously generated narration and music. New combat sound effects are synthesized in code. The game does not connect to generative AI services to create content during gameplay.

## 出貨核對

問卷以最終玩家會看到／聽到的內容填寫，並依實際AI敘事文字、其他沿用內容補充；不能把本批程式分鏡／SVG／合成音效誤填成「整個遊戲沒有AI」。本草稿不等於所有素材的第三方權利已確認，也不能取代正式內容分級或既有人物／組織風險審查。

來源與保全方式見Higgsfield-INK-SOURCE.md；舊Higgsfield-PILOT-SOURCE.md只作歷史參考。原PNG／原MP4保留，去背與排圖是有紀錄的衍生製作；不把衍生圖聲稱成位元組未變的原檔。

官方依據：[Steam內容問卷](https://partner.steamgames.com/doc/gettingstarted/contentsurvey)，2026-12-24已查核；玩家使用的預生成AI內容屬Pre-Generated，揭露不解除內容合法與權利責任。

程式紙標籤的原創SVG／逐格折紙動作沒有新增媒體生成請求；支持者重用既有AI志工素材，不增加獨立AI原畫或來源影片數。水滴在runtime以核准RGB乘色提亮，原PNG未變。這些不同製作方式不免除整個出貨遊戲既有AI內容揭露。
