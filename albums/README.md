# 厳選アルバム

`albums.js` は、設定の「厳選アルバム」で流す写真の一覧です。写真は Unsplash と Wikimedia Commons から直接表示します。
ここに置くのは所在（URL）、撮影者、写真のページ、当たった検索語だけで、写真のファイルも鍵も入れません。
アルバムごとに `key`・`group`（設定での見出し。並びは最初に出てきた順。無ければ「その他」）・`name`・`photos` を持ちます。新しいアルバムにも `group` を付けます。
URL の `ixid` は Unsplash が付ける印で、鍵ではありません。取り除かずに残します。

## 選びかた

候補を検索で集め、テーマごとに下選びをしてから、大きな画像で見直して 25 枚前後に絞ります。良い写真が足りないテーマは、枚数を埋めません。

- 被写体：誰も撮らないような普通の場所。交差点、店先、停まった車、電柱と電線、看板、平屋の建物。人の暮らしの痕跡はあるが、人はいないか小さい
- 構図：水平で、正面から。立った高さ、中景。隅まで読める。スティーブン・ショア『Uncommon Places』の感覚（写真家ではなく、被写体・構図・色合い・雰囲気を重視する。2026-12-31 本人）
- 色：少し褪せた自然な色。平らな昼の光か、柔らかい朝夕の光
- ミニマル：要素は 1〜2 つで余白が広く、色が静か。屋外も幅広く取る
- 外すもの：絵葉書や名所、派手な夕焼け、強い加工、人物が主役、広告だけの写真、白黒、日付入り、廃墟、AI や合成の疑い

## 検索語（Unsplash、横長、1 語 30 件）

審査まで済んだもの：

| テーマ | 語 |
| --- | --- |
| `america` 何でもない場所 | empty small town main street film / motel exterior parking lot / intersection power lines small town / old gas station roadside / suburban house street film photography |
| `japan` 日本の街 | rural japan town street / japan old shop front street / japan residential street film / japan seaside town houses / japan small town evening street |
| `room` 静かな部屋 | chair by the window light / cup on table window light / curtain soft light empty room / quiet interior film photography / rainy window table |
| `field` 田園と空 | wheat field farmhouse clouds / rice paddies village / rolling farmland distant village / hay bales farm evening / country road farmhouse overcast |
| `siberia` シベリアとソ連の団地 | soviet apartment blocks winter / russian village wooden houses snow / panel buildings courtyard winter / lake baikal winter village / russia small town film photography |
| `rain` 雨と駅 | empty train station platform night / rainy street night reflections quiet / train window rain / small railway station dusk / wet street lamp evening town |
| `dawn` 夜明け前の店と市場 | closed shop front early morning street / empty market stalls street morning / bakery lit window before dawn / corner store storefront portra 400 / fish market harbour early morning |
| `seaside` 冬の海辺の町 | seaside town winter empty promenade / off season beach kiosk closed / coastal town street parked cars overcast / seaside hotel facade overcast / beach huts winter grey sea / beach huts winter / closed ice cream kiosk seafront / seafront guesthouse facade / amusement arcade closed / empty seaside car park / Hokkaido coastal town / Jersey Shore winter motel |
| `island` 島と渡し船 | small ferry dock island / ferry deck bench sea film / island village harbour houses / ferry terminal waiting room / fishing boats small island overcast / ferry terminal parking lot / ferry ramp / ticket office pier / car ferry deck empty / fishing port Japan / Setouchi island port / Hebrides ferry slipway / Cheung Chau pier |
| `port` 工場町と港湾 | industrial town houses factory chimney / harbour industrial street overcast / factory street parked cars film photography / warehouse facade loading dock / harbour warehouses evening quiet |
| `east` 旧東欧の地方都市 | poland small town street overcast / romania town apartment blocks street / bulgaria small town street / tram stop eastern europe overcast / czech small town houses facade / osiedle blok parking / przystanek tramwajowy / panelák sídliště / bloc cartier Romania / garage row Poland / Ostrava street |
| `pass` 高原と峠の道 | mountain pass road house roadside / roadside cafe mountains parking / highland village road overcast / mountain road guardrail fog / plateau road telephone poles / mountain village street parked car film / mountain pass restaurant parking lot / bus stop mountain village / gas station mountains overcast / Kyrgyzstan village road |
| `public` 誰もいない公共の場所 | empty public swimming pool building / empty waiting room chairs / empty school building courtyard / empty playground apartment overcast / laundromat interior empty |
| `north` 北の果ての集落 | greenland houses village / iceland small town street houses / faroe islands village houses overcast / norway fishing village winter / longyearbyen houses / Nuuk apartment block / Sisimiut street / Iceland petrol station / Isafjordur street / Torshavn residential street / Vardo Norway street / Kirkenes street / Barentsburg building |
| `minimal` ミニマル（屋外） | lone house wide empty sky minimal / plain wall single window minimal muted / pier fog minimal calm / lone tree snow field minimal / single street lamp empty sky minimal / empty parking lot sky minimal / bus shelter lonely road / bench facing sea overcast / power lines pale sky minimal / fence in snow minimal / small boat calm water fog / house corner pastel wall sky |
| `local` 無人駅とローカル線 | rural train station japan / unmanned station platform countryside / small railway station bench empty / railway tracks rice field japan / local train countryside station film / railroad crossing rural town / 踏切 田舎 / Hokkaido station / 木造駅舎 |
| `danchi` 日本の団地と郊外 | japanese apartment complex danchi / water tower apartment japan / japan suburb apartment building balcony / bicycle parking apartment japan / japan residential park playground empty / tokyo suburb housing overcast film / 団地 / 公団住宅 / 団地 公園 / Japan housing complex / Japan residential street / apartment stairwell japan exterior / japan playground slide apartment |
| `night` 夜の住宅街 | quiet residential street night lamp / vending machine night street japan / house window light night street / suburban house at night lights / parked car street light night film / alley night lamp quiet / house at night porch light / blue hour neighborhood street / corner store night empty / apartment building night windows |
| `cars` 停まっている車 | old car parked wall / car covered in snow street / vintage car parked in front of house / empty parking lot single car / parked car overcast film photography / classic car garage door sunlight |
| `celtic` アイルランドとスコットランドの田舎道 | ireland country road stone wall / scotland white cottage road / irish village street overcast / scottish highlands bus stop / rural ireland petrol station shop / isle of skye house road overcast / Scottish village shop / Donegal bungalow |
| `med` 季節外れの南ヨーロッパ | greek village off season empty street / closed shutters mediterranean town / empty square italian village afternoon / southern italy small town street car / portugal village white wall street / spain empty town street siesta / closed beach bar winter / Puglia empty street / Sicily village parked car / Crete village street cars / Croatia coastal town winter street |
| `wall` ミニマル：壁と影 | shadow on wall minimal architecture / white wall single window shadow / staircase shadow wall minimal outdoor / pastel wall door sunlight minimal / diagonal light wall minimal / concrete wall tree shadow |
| `horizon` ミニマル：海と水平線 | calm sea horizon minimal / pier sea fog minimal / buoy calm sea minimal / distant ship horizon minimal / swimming ladder sea minimal / breakwater sea overcast minimal |
| `motel` 道ばたのモーテルと食堂 | motel exterior empty parking lot / motel sign daytime roadside / roadside diner exterior daytime / motel doors row film photography / drive-in restaurant exterior daytime / roadside motel overcast |
| `petrol` ガソリンスタンド | old gas station small town daytime / petrol station europe overcast / gas station film photography daytime / gas station rural japan / gas pumps vintage storefront / petrol station countryside empty |
| `shotengai` 商店街と個人商店 | 商店街 / shotengai shopping street japan / japanese small shop storefront daytime / barber shop japan exterior / kissaten coffee shop exterior japan / japan closed shutters shopping street |
| `yukiguni` 雪国の町 | japan snow village street / hokkaido winter town street / otaru winter street houses / snow covered houses japan / aomori winter / japan snowy road rural |
| `lake` 湖と貸しボート | rowing boats lake dock overcast / swan boat lake empty / lakeside village foggy / boat house lake calm / wooden pier lake fog morning / lakeside hotel off season |
| `court` 誰もいない校庭とコート | empty basketball court outdoor / empty football pitch overcast / empty tennis court / baseball field empty / school playground empty daytime / empty outdoor swimming pool |
| `oz` オーストラリアとニュージーランドの町 | australia country town main street / outback pub australia / new zealand small town street / weatherboard house australia / australian corner shop milk bar / new zealand rural house road |
| `busstop` バス停 | bus stop shelter rural empty / bus stop bench daytime overcast / bus shelter concrete roadside / bus stop japan rural / バス停 / bus stop small town film photography |
| `prairie` 穀物倉庫と給水塔 | grain elevator small town / prairie town street canada / saskatchewan grain elevator / barn silo overcast road / midwest farm house road / water tower small town |
| `nordic` 北欧の港町 | swedish village red houses harbour overcast / norwegian harbour boathouses / danish fishing village houses / summer cottage sweden exterior / finnish small town street / boathouse archipelago sweden |
| `caucasus` コーカサスと中央アジアの町 | georgia country small town street caucasus / armenia town street apartment / kazakhstan town street / mongolia small town houses / tbilisi courtyard balcony / uzbekistan street parked car |
| `steppe` 草原 | （`caucasus` と同じ検索から、ゲルや草原の写真を分けた） / mongolia steppe ger / kazakhstan steppe / kyrgyzstan yurt pasture / inner mongolia grassland house |
| `southam` 南米の南の町 | patagonia small town street houses / ushuaia street houses / chile small town street parked car / uruguay town street old car / argentina rural town street / valparaiso corrugated houses street |
| `taiwan` 台湾の路地 | taiwan small town street / taipei old apartment building street / taiwan scooter residential alley / taiwan rural train station / keelung houses harbor / taiwan old shop front / taiwan old house street / taipei apartment alley / tainan street / taiwan rural town street / keelung street / hualien street |
| `lighthouse` 灯台 | lighthouse keeper house overcast / small lighthouse pier overcast / lighthouse harbour fog minimal / lighthouse iceland road / red white lighthouse empty road / lighthouse japan coast |
| `desert` 砂漠の町 | desert town street / marfa texas street / mojave desert house / joshua tree town building / desert trailer home / new mexico adobe house street |
| `wires` 電柱と電線 | power lines houses sky / utility pole street japan / telephone poles road field / electric pole blue sky minimal / 電柱 / power lines sunset neighborhood |
| `okinawa` 沖縄の町 | okinawa street / okinawa house / okinawa old building / setouchi town / onomichi street / japan island village street |
| `fog` 霧の日 | foggy street houses / fog small town morning / foggy road power lines / foggy neighborhood parked car / fog parking lot / foggy field house |
| `baltic` バルト三国の町 | estonia small town street / latvia wooden house street / lithuania town apartment blocks / riga wooden houses street / tallinn kalamaja street / baltic seaside town off season / riga street / vilnius street / kaunas street / tallinn wooden house / estonia village / latvia town |
| `ukhouse` イギリスの住宅街 | terraced houses street england / british suburban street / english seaside terrace / council estate uk / corner shop england / brick houses street overcast uk |
| `canal` 運河の町 | canal town houses quiet / narrowboat canal overcast / dutch canal village / canal lock house / canal towpath morning / small canal street parked bikes |
| `stairs` 坂と階段 | hill town stairs houses / steep street houses / stairway alley japan / sloping street parked cars / 坂道 / concrete stairs residential |
| `korea` 韓国の路地 | seoul alley houses / busan hillside houses / korea old street shop / korea small town / incheon street / jeonju street |
| `france` フランスの地方都市 | france village street / french small town / normandy town street / brittany houses / france cafe closed / lyon residential street |
| `alps` アルプスの村 | swiss village road / austria village houses / alpine valley farmhouse / south tyrol village / mountain village overcast / slovenia village |
| `cinema` 古い映画館 | old movie theater facade / small town theater marquee / closed cinema building / vintage cinema sign / drive in theater |
| `funfair` 季節外れの遊園地 | closed amusement park winter / empty fairground / ferris wheel fog / carousel closed / empty amusement park / seaside fairground overcast |
| `rooftop` 屋根と屋上 | rooftop laundry / rooftop water tank / rooftops overcast city / rooftop antenna sky / rooftop parking empty |
| `snowmin` ミニマル：雪 | snow field minimal house / snow fence minimal / lone tree snow field / snow covered car minimal / snowy road minimal / hokkaido snow minimal |
| `laundromat` コインランドリー | laundromat exterior / laundromat empty / coin laundry night / laundromat window / launderette street |
| `barber` 床屋と小さな店 | barber shop exterior / barber pole street / old hair salon storefront / small shop front closed / hardware store front |
| `trainwin` 車窓の景色 | train window view countryside / train window rain / bus window view / view from train snow / train window fields |
| `hongkong` 香港とマカオ | hong kong old building / hong kong public housing / hong kong side street / macau street / hong kong tram street |
| `portugal` ポルトガルの町 | portugal village street / lisbon side street / porto houses street / alentejo town / portugal tiles house |
| `minfog` ミニマル：霧と一軒家 | minimal fog field / minimal desert road / minimal sand dune / minimal lone house / minimal power line sky |
| `minsand` ミニマル：砂漠と道 | （`minfog` と同じ検索の結果から分けた） |
| `konbini` 夜のコンビニ | （`bakery` と同じ検索の結果から分けた） |
| `bakery` 食料品店と新聞スタンド | bakery storefront, small grocery store exterior, corner shop night, newsstand street, fruit shop front |
| `parking` 駐車場 | empty parking lot, parking garage interior, parking lot night lamp, shopping mall parking empty, rooftop parking |
| `netherlands` オランダとベルギー | dutch village street, netherlands residential street, belgium town street, dutch polder road, belgium coast town |
| `greece` ギリシャの町 | greek village street, greece town winter, crete village alley, athens residential street, greek island harbour off season, crete village, greek town street |
| `turkey` トルコの町 | turkey village street, istanbul side street, anatolia town, turkey old houses street, cappadocia village road, istanbul old neighborhood, izmir street, turkey small town |
| `mingreen` ミニマル：丘と一本の木 | minimal green field tree, minimal hill sky, minimal lake pier, minimal sky cloud rooftop, minimal beach umbrella |
| `minpier` ミニマル：桟橋とパラソル | （`mingreen` と同じ検索の結果から分けた） |
| `phonebooth` 公衆電話と自動販売機、郵便受け | phone booth street, mailbox rural road, vending machine street night, park bench empty, bus shelter empty |
| `factory` 工場とサイロ、給水塔 | factory exterior blue sky, grain silo, industrial building minimal, water tower town, warehouse facade |
| `outback` オーストラリアの道 | australian country town, outback road, australia suburban house, new zealand small town, tasmania town（町の写真は `oz` に足した） |
| `classroom` 教室と図書室 | empty classroom, school hallway empty, library interior empty, waiting room empty, hotel corridor |
| `hallway` 廊下と待合室 | （`classroom` と同じ検索の結果から分けた） |
| `balkans` バルカンの町 | croatia village street, serbia town street, albania town street, bosnia town street, romania village street, bulgaria town street, belgrade street, sarajevo neighborhood, bucharest street, zagreb street, montenegro village |
| `mexico` メキシコの町 | mexico town street, mexico colorful house facade, oaxaca street, mexico roadside, guanajuato alley |
| `minsign` ミニマル：標識と街灯 | minimal road sign sky, minimal street lamp sky, minimal building blue sky, minimal boat sea |
| `minroof` ミニマル：建物の角と空 | （`minsign` と `factory` の検索の結果から分けた） |
| `bench` ベンチのある場所 | empty park bench fog, park bench autumn leaves empty, bench overlooking sea |
| `playground` 誰もいない遊び場 | empty playground, playground winter |
| `diner` 喫茶店と食堂 | diner interior empty, old cafe storefront, kissaten japan coffee shop, coffee shop window evening |
| `terrace` カフェのテラスと椅子 | cafe chairs outside empty（ほかは `diner` の検索の結果から分けた） |
| `church` 小さな教会 | small white church field, wooden church village, roadside chapel, country church overcast |
| `airport` 空港と飛行場 | small airport terminal empty, airplane parked overcast, airport window empty seats, airfield hangar |
| `pool` プール | empty swimming pool outdoor, public pool minimal, motel pool, lido swimming pool, diving board pool |
| `vietnam` ベトナムとタイの町 | vietnam street alley, hanoi old houses street, thailand small town street, bangkok shophouse street, saigon apartment building |
| `germany` ドイツの町 | german small town street, berlin apartment building street, germany village road, leipzig street, germany residential houses overcast |
| `minboat` ミニマル：小舟 | lone boat calm sea minimal, small fishing boat fog minimal, sailboat horizon minimal |
| `minsail` ミニマル：帆とヨット | （`minboat` の検索の結果から分けた） |

次に試す語（まだ集めていないもの）：

| テーマ | 語 |
| --- | --- |
| `dawn` | empty market hall morning / closed market stalls / shotengai shutters morning / bakery storefront exterior / closed kiosk |
| `port` | mill town street / grain elevator main street / fishing harbour sheds / port town side street / truck yard overcast |
| `public` | laundromat exterior / motel swimming pool / bus station waiting room / school gymnasium empty / empty tennis court |
| `minimal` | garage door wall shadow / rural train platform fog / lifeguard chair fog / lone petrol station dusk / mailbox snow road / Hokkaido shed snow |

`amusement arcade closed`、`osiedle blok parking` は店内や地下駐車場ばかりで、使える写真がほとんど出なかった。
`med` は「季節外れの地中海」として集めたが、残った写真の多くがポルトガルやカナリア諸島（大西洋側）だったので、名前を「南ヨーロッパ」にした。`celtic` からは、南イングランド・ウェールズ・マン島・フェロー諸島らしい写真を外した。

本人の指示で外した写真（集め直すときに戻さない）：`local` の `utS87DynQsjk`・`uHX6N0By_Llw`・`uHMHiadFfMXs`・`uj8W2oKHjzeo`・`uhvMzFf0XuOU`・`ujKRf8hgecqo`（日本の駅に見えない）。「unmanned station platform countryside」のように国の入らない語は海外の写真を混ぜるので、日本のアルバムでは japan や日本語を付け、写っているものでも日本か確かめる。

`local`・`danchi`・`night`・`celtic`・`med` は 2027-01-01 に 2 回目の検索で足した（計 77 枚）。結果が 0 件だった語：ニュータウン / Takashimadaira / Tama New Town / Ireland village main street / Irish petrol station / rural bus shelter Scotland / Hebrides house road / pebbledash houses Scotland / Connemara road house / 無人駅 / 待合室 駅 / Kominato Railway / ローカル線 / Sardinia village street。

`busstop` から下の 8 テーマは 2027-01-01 の追加（202 枚）。結果が 0〜3 件だった語：bus stop japan rural / バス停 / danish fishing village houses / finnish small town street / latvia wooden house street / riga wooden houses street / estonia small town street / tallinn kalamaja street / kazakhstan town street / tbilisi courtyard balcony / patagonia small town street houses / chile small town street parked car / prairie town street canada / midwest farm house road / barn silo overcast road / taipei apartment alley / hualien street。長い語ほど 0 件になりやすいので、地名は「地名＋1 語」にする。
`baltic`（バルト三国）は 1 回目の検索ではドイツやポーランドの海岸が多く見送ったが、都市名＋1 語で探し直して足りた。`nordic` からは、カナダ（ルーネンバーグなど）の写真を外した。

`desert` から `canal` までの 7 テーマと `steppe` の追加は 2027-01-01 の 3 回目（200 枚）。結果が 0〜5 件だった語：setouchi town / kyrgyzstan yurt pasture / new mexico adobe house street（ここまで 0 件）/ okinawa house / onomichi street / japan island village street / english seaside terrace / council estate uk / inner mongolia grassland house / mojave desert house / kazakhstan steppe。
`okinawa` は、福岡らしい街の写真や首里城などの名所、水族館を外したので 19 枚にとどまった。`ukhouse` からは、カナダの住宅街と土産物店、廃墟を外した。

`stairs` から `snowmin` までの 8 テーマは 2027-01-01 の 4 回目の追加（225 枚）。0 件の語はなく、少なかったのは lyon residential street（2 件）と 坂道（6 件）。`funfair` は冬と秋と曇りの日が混ざるので、名前を「季節外れの遊園地」にした。`stairs` からは平らな路地を、`cinema` からは空を描き替えた写真と閉業した普通の店を外した。
写っているものだけで国を断定できない写真は、`GET /photos/:id` の `location` で確かめられる（1 枚につき 1 回、毎時 50 回の枠に入る。空のことも多い）。

`laundromat` から `minsand` までの 7 テーマは 2027-01-01 の 5 回目の追加（222 枚）。同じ日に、場所を確かめられた 8 枚を `alps` に 1 枚、`france` に 5 枚、`korea` に 2 枚足した。0 件の語はなく、少なかったのは hardware store front（1 件）、alentejo town（3 件）、laundromat window（5 件）。`hongkong` からは夜のネオンと人の多い通りを、`portugal` からはポルトのリベイラ地区の絵葉書ふうの写真を、`minfog` からは CG の家と強い夕焼けを外した。

`konbini` から `minpier` までの 8 テーマは 2027-01-01 の 6 回目の追加（240 枚）。0 件の語は crete village alley と cappadocia village road。`bakery` からは土産物の売店と人が大きく写る店を、`netherlands` からは場所の裏付けがないベルギーの路地と派手な青空の並木を、`greece` からは日付入りの 1 枚と観光客が目立つ写真を、`turkey` からは色の加工が強い写真を外した。`parking` の CG らしい 2 枚、`mingreen` の CG らしい 1 枚と白黒・強い夕焼けも外してある。看板の「MARKFT」（`bakery`）は撮影者が題名で触れている実物の誤字で、合成ではない。

`phonebooth` から `minroof` までの 9 テーマは 2027-01-01 の 7 回目の追加（267 枚）。同じ回に `busstop` へ 10 枚、`oz` へ 12 枚を足した。題名だけでは国が分からない 30 枚余りは `GET /photos/:id` の撮影地とタグで確かめ、違う国だったものはない。`mexico` からはニューメキシコ州（米国）の写真と場所の裏付けがない壁の写真を、`factory` からは廃墟・白黒・夕焼けを、`minroof` からは空を差し替えたように見える 2 枚を外した。公園のベンチ（22 枚）と、海に浮かぶ小舟（21 枚）は数が足りないので、この回では見送った。

`bench` から `minsail` までの 11 テーマは 2027-01-01 の 8 回目の追加（336 枚）。前の回に見送ったベンチと小舟は、検索を足して数がそろった。`vietnam` と `germany` は、看板や旗、市電の行き先など写っているもの、題名、`GET /photos/:id` の撮影地やタグのどれかで国の見当がつくものだけを残し、手がかりのない写真は雰囲気がよくても外した。`germany` からはスイスの町が 1 枚見つかり、外した。`church` からは強い加工と白黒に近いもの、`pool` からは廃墟に近いものと別荘の広告のような写真を外した。テーマ集めは、この回でいったん休止。

## DOCUMERICA（1970年代のアメリカ、米国環境保護庁の記録写真）

クラウドからは Commons が 429 を返すが、本人の PC の Chrome からは普通に見られた（2027-01-01）。候補は Chrome を使う別セッションが目で選び、組み込みは `index.html` を持つセッションで行う。

- `candidates-documerica.json`：最初の候補 26 枚。公文書館の目録と照合し、使用制限は 26 枚とも Unrestricted、撮影者は 25 枚が一致（556984 はどちらも不明）
- アルバム `documerica` に入れたのは 22 枚。保留は 554483（補正した人の名が著作権者として画像に残る）、553097・552526・551584（色かぶりが強い）。実物での表示は未確認
- 8 テーマの候補 177 枚（ブランチ `claude/candidates-documerica-8` の `albums/candidates-documerica-8.json`）も目録と照合した。177 枚とも目録にあり、使用制限・閲覧制限は Unrestricted、撮影者も一致
- そのうち 166 枚を 8 アルバム（`dmainstreet`・`dgas`・`dhouses`・`dplains`・`ddesert`・`dmodern`・`dfogsnow`・`dhawaii`）に入れた。保留は、色かぶりが強めの 557155・552454・555405・552508・544017・546480・547153・543384、四隅が白い 549157、テーマから外れる 545879・542568。実物での表示は未確認
- `documerica-leads.json`：上の 8 テーマを探すのに使った手がかり。公文書館の目録（AWS の公開データ `nara-national-archives-catalog`、record group 412）の全 15,981 件から、題名と撮影地だけで機械的に拾ったもの。写真は見ていないので外れも多く、Commons に無いものもありうる
- `albums.js` の `file` は `a/ab/名前`（`a/ab` は、空白を `_` にした名前の MD5 の先頭）
