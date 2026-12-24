# Higgsfield墨線版素材來源

日期：2026-12-24。這是目前game_team主線的來源記錄；沒有新增真人對應，也沒有改動卡牌規則或數值。

## 插畫

12張明亮墨線原始PNG位於assets/ink/common_01～05.png、spells_01～06.png及pundit_front.png，源自Higgsfield，實際圖片job回報為Seedream 5.5。原檔合計56個設計槽，採用54種AI插畫；spells_06的空頭支票格有假文字而未採用，cards.blank_check改用獨立自製blank_check.svg。舊common_03名嘴格因側身由新版斜前方名嘴取代，同樣保留原檔但不再顯示；不是新增第21種AI角色。不能把完整來源PNG說成每格皆採用、無字或所有物件完整。

原PNG保留原位元組、hf-job-id與caBX來源欄位，遊戲以region metadata取圖；common_05下排使用不等寬格框完整分開民調角色與貨車。角色PNG以Godot匯入設定限制1024，不修改來源檔。招式插畫部分桌面、桿、浪線等是滿版構圖局部裁切，沒有切進相鄰白溝；這與透明角色的完整全身驗收不同。

## 已採用攻擊動作

|look|來源job|依job回報的模型|Runtime圖集|
|---|---|---|---|
|academy|4934c80e-c2df-4906-9ea7-27b8a7e47903|Seedance 2.5|assets/ink/academy_attack.png|
|auntie|2e188dcc-f347-4682-b6e6-73176cd7363f|hf_mult_motion_control|assets/ink/auntie_attack.png|
|bear|856ae26f-df0d-475b-ac79-f1c702f89cfe|Seedance 2.5|assets/ink/bear_attack.png|
|chief|67362e2c-4a6e-4409-b4cb-0891e9757978|Seedance 2.5|assets/ink/chief_attack.png|
|drop|702fc288-7863-4523-bb82-705ff89b622a|Seedance 2.5|assets/ink/drop_attack.png|
|duck|98c4845d-f3f8-4977-959d-6048d603bc4d|Seedance 2.5|assets/ink/duck_attack.png|
|duckling|1b085bf1-530f-4dac-b9b2-d06c7a130865|Seedance 2.5|assets/ink/duckling_attack.png|
|reporter|3d7fddb5-a819-400c-a7b8-e3bbd83144e9|Seedance 2.5|assets/ink/reporter_attack.png|
|troll|e2c4de80-3a34-464c-8a59-07b6652f1010|Seedance 2.5|assets/ink/troll_attack.png|

九段均由root看過來源影格、確認40格與接觸點後採用。黑熊HD的提示詞繼承自54eef629-7949-48ff-98c5-b74b2dffd8a9草稿任務，保留繼承來源，不捏造另一份HD提示詞。auto只是請求值，模型名稱以保存的實際job回報為依據。

里長伯保留珊瑚背心、金色褲與原持紙卷，使用已採用黑熊影片作動作參考；終掌為來源第50格、正式序列第20格（從0起算）。來源帳本的request_chain保留生成請求的media roles／IDs及HD draft繼承鏈，公開時去除本機路徑與暫存URL；參考動作不等於新增人物對應。

原MP4不改；逐格衍生圖由本機程式去背、挑格、共同縮放與平移製作，沒有逐格置中。key v4保留角色內部顏色，局部邊緣退混會改變衍生RGBA，不能說衍生圖與原片像素完全相同。圖集原尺寸匯入、不設1024上限；每張RGBA名目解碼量小於8MiB，戰鬥按需載入，不預載全部動作。

此時九種原畫look已採用逐格攻擊，另11種原畫look尚缺採用動作，包含退回須重做來源；不是20/20動作完成。

記者採來源f45／slot17、講師採f46／slot18的低踢，明列lower_body／near_foot，目標使用另行root核准的腳踝、脛部或下部外殼點。兩段以同一份本機原創程式關節示範影片作動作靈感；該示範不是AI生成，也不是玩家角色素材，更不是保證逐關節複製的Motion Control。來源分包保全示範原MP4及其hash；示範程式碼與原始metadata留在私有專案，只公開hash與私有留存說明，不發佈程式原碼或授予原碼授權。兩段實際生成影片仍各自逐格驗收並保存原片。

水滴採f63／slot19的低位跨胸短拳，明列lower_body／image_left_glove；主要植足與小幅屈膝，不宣稱精密跨步、大幅轉腰或40種不同姿勢。原提示指定另一側手，但實際來源以原本空著的畫面左手出拳、右手收守；依實際空手動作獨立驗收，保留原提示，不聲稱精準照提示或driver轉移。它另用一份原創程式短掌示範作靈感，採用相同的原MP4保全、私有程式／metadata只公開hash政策。原PNG與原片未改色，runtime卡圖及攻擊共用核准淡紫RGB乘色；顯示調色不等於原來源已改寫。

## 本批程式素材與沿用音軌

開場改用scripts/ink_story.gd的程式墨線分鏡，仍重用已採用AI角色素材；assets/audio/intro.ogg沿用原旁白與配樂，沒有新生成音樂／旁白。新增掠風、接觸、踏步音由scripts/combat_audio.gd程式合成，並非Higgsfield音訊輸出。空頭支票SVG同樣為程式自製。

開場交鋒前後的bear_idle_start／end.png直接取已採用黑熊atlas第0／39格，保留同一格完整RGBA像素、尺寸與定位，沒有補畫或新生成；來源原atlas已包含在動作來源包。兩張小圖各170,208 bytes名目RGBA量，讓待機銜接不必持續載入整張動作表；重建及像素核對由tools/build_intro_guards.py執行。

## 費用、來源包與權利

本批只用既有免費試用／免費grant，請求明列use_credits:false，未加購、新訂閱或改用付費API。保存的payment列為usage_limit／credits0；個別repair或grant以原始來源記錄及政策標示，不把缺失付款欄位冒充完整扣點憑證。12張是現行原PNG數，不是所有歷史生成呼叫數，暗色稿、退回動作與修圖仍保存於研究紀錄。

完整來源與採用狀態在專案research/art-refresh-2026-12-24/generation_plan.json、generation_sessions.json、asset_ledger.json、motion_ledger.json與game/assets/art/spritecook-assets.json。來源ZIP／動作分包與provenance-index.json索引另外提供於PCK外。靜態原圖包、動作分包與索引合計涵蓋原PNG、已採用原MP4、選格、提示詞、參考圖與去除本機絕對路徑／暫存上傳網址的公開帳本；不把單一ZIP說成包含全部動作。各包以不超過90MiB為封裝目標，不刪除或降畫質來省略來源；不打包所有退回草稿，也不將原MP4放入runtime素材。

本機reference PNG有其SHA記錄；沒有上傳ID與檔案hash綁定證據的部分會明示，不把目視辨認當作上傳hash驗證。CRC／hash證明來源保全，不代表已獨立驗證C2PA簽章。

Higgsfield官方允許輸出商用，但第三方權利與可辨識人物風險仍需另外確認，且保留來源標記。[官方商用說明](https://higgsfield.ai/creator-hub/help-center/account/who-owns-my-generations-and-can-i-use-them-commercially)、[現行條款](https://higgsfield.ai/terms-of-use-agreement)，已於2026-12-24查核。玩家看到／聽到的AI內容依Steam內容問卷揭露。本文件不是法律意見。

08:05中途費用查核（`cost_audit_0805.json`）：一般點數60、試用點數50，均與起點相同；未加購或新訂閱。Genjutsu單次免費grant已用完，Isekai獨立grant仍有2。這是完成三段採用動作及靜態修版後的中途查核，不是其餘動作全部完成後的結算，也不等於尚未生成影片已取得付款憑證。

09:11中途免費核對（cost_audit_0911.json）：一般點數60、試用點數50仍未減少；本次四動作來源與12組38,385項來源程式檢查通過。正式封包與部署以各次發布證據為準，後續未完成動作不列入採用數。

本次增量：鴨鴨助理採來源f54／序列slot25，刺蝟酸民採首個全伸f41／slot22；原片與40格均由root看過並批准。刺蝟中段手機被護臂合理遮擋、之後同手重現，不能稱逐格完整可見。兩者均0音軌、沒有新增真人對應。

另接入獨立程式紙標籤動作、支持者重用及水滴顯示乘色，見Program-TOKEN-SOURCES.md；它們不多算Higgsfield原畫或影片。原source PNG／key處理保全不代表runtime展示色不變。13組50,410項來源程式檢查已通過，09:44中途點數仍60／50；實際新封包與部署以另列發布證據為準。
