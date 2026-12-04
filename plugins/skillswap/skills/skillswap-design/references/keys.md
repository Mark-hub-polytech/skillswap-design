# Компоненттер: кілттер және қасиеттер

Файл: SkillSwap Design System, fileKey `wovPgJOJ5aBCrXk2lVTO3q`. Барлығы 32 (Spinner, ReviewCard, Header, OnboardingSlide — жалғыз COMPONENT, қалғаны COMPONENT_SET).

## Қалай қою керек

Кітапхана жарияланған және макет файлында қосулы болуы керек (Assets → Libraries).

```js
// SET үшін: жиынтықты импорттап, вариантты қасиет аты бойынша таңда
const set = await figma.importComponentSetByKeyAsync(KEY);
const v = set.children.find(c => c.name === "Variant=Primary, Size=M, State=Default");
const inst = v.createInstance();
// қасиеттер: ключтері "Label#12:34" түрінде, сондықтан префикс бойынша тап
const k = Object.keys(inst.componentProperties).find(x => x.startsWith("Label#"));
inst.setProperties({ [k]: "Жіберу" });

// COMPONENT үшін:
const comp = await figma.importComponentByKeyAsync(KEY);
const inst2 = comp.createInstance();
```

Вариант аты форматы: `Property=Value, Property=Value` (қасиет реті кестедегідей). Барлық комбинация бар (толық көбейтінді).

Instance-тың мәтін қасиетінің әдепкісі барлық варианттарға ортақ, сондықтан мәтінді әрқашан өзің орнат.

## Кесте

| Компонент | Түрі | Key | Node id |
|---|---|---|---|
| Button | SET | `4aa080f94830bbdd0146ea9cdb6621461c89d5bf` | 6:134 |
| Input | SET | `5a856ff14780976849e2b24891e4d5271b6ec80f` | 7:66 |
| Textarea | SET | `a08d170dd6ff626af6acdda0b20dff27ca637842` | 114:58 |
| Avatar | SET | `4cf4d1e37668a36162c05fd279295f5015923abc` | 8:20 |
| SkillTag | SET | `a3fa24ed5a6b92e025ee86b40eea9313174712ac` | 8:39 |
| StatusBadge | SET | `35287be32d1a8c707b1f9ebfed0c09437088e6c8` | 8:46 |
| Switch | SET | `ee88aec5e7f1fc3a85d60d8455638e2927a49e7a` | 33:89 |
| Checkbox | SET | `93b509839cb9f57d2e752adbe0054baae18242cd` | 119:51 |
| Radio | SET | `b11fe40b75f76cb0723b7ce5145bf0584dc06f9c` | 125:25 |
| RatingStars | SET | `a2defe81a1f24e46e9396f0f3d5eeaf3ee3dc1e2` | 34:121 |
| Spinner | COMPONENT | `dc696ce94993b52a1cb75165159df11ccb1b884b` | 34:2 |
| PageDots | SET | `5dc7f368cc2cec5c983c2481ef3fe7e6e9d240a2` | 35:14 |
| ListItem | SET | `88b85a2c8b1d46cd87d7cc69ea3e1f337a231b10` | 33:196 |
| ProgressBar | SET | `c55280dc5d9d845946a2436b756231bf7304ec70` | 77:44 |
| VideoPlayer | SET | `c46355af9f1ce5bf0408b241bee6d70f24455bf5` | 86:39 |
| MessageBubble | SET | `a9e69d52acade4452801df8dd949c073990de482` | 99:5064 |
| DatePicker | SET | `82ddeb44d3a13cbfaf9499f91ec272e27eeec28f` | 111:5864 |
| DateCell | SET | `80d548564d28b6c4306e44b729115c5048e6cb83` | 110:21 |
| ReviewCard | COMPONENT | `c71c13072be50ffcbfadfa2561cd61b10bf472f7` | 34:122 |
| ProfileCard | SET | `f27f339ef2937e654b692dd5df4adb9f22c5eee4` | 17:138 |
| CourseCard | SET | `2294f52aa90bce0aaf5d44632c170c55105dee22` | 18:180 |
| SwapRequestCard | SET | `c731bc0631b8cad67ea1793d0ad4ce1468f2c6de` | 18:397 |
| TabBar | SET | `d55de8587ae76a2b38bcd92c20f31656d554675f` | 19:198 |
| TabItem | SET | `5f726b42b03a0f5dd0e47d08dc49a2c2bdb1e8e1` | 19:12 |
| Header | COMPONENT | `6a97278e282ba3d379be80fbe79206185e370737` | 19:199 |
| NavLink | SET | `a5822ea8a6a7bf94a3fa8a72eef88855f01ee7bb` | 48:16 |
| NavBar | SET | `bd66f91fb54cdc6c5ceae35fe7161306b024418e` | 48:164 |
| SegmentedControl | SET | `da13554d21ae24ff4ba6c5aec7a0832a6003326d` | 22:126 |
| Modal | SET | `ea785e21ce8416c04ee179e9da7a66ba0b1edfab` | 20:88 |
| Toast | SET | `40737d622aeda8d2bea4ab991413c8a98b30fb6d` | 121:36 |
| ResultState | SET | `11c28378fb75cf3cc91d4f1e6ed56223776a5e17` | 34:24 |
| OnboardingSlide | COMPONENT | `daa2961aa4827877ffd0e205f38000ac0ee3f447` | 35:15 |

## Button

- Key: `4aa080f94830bbdd0146ea9cdb6621461c89d5bf` (SET)  
- Node id: `6:134`  
- Қашан: Басты әрекет — Primary (экранда біреу), қосымша — Secondary, үшінші деңгей — Ghost. Hover тек desktop.  
- Варианттар: Variant=Primary|Secondary|Ghost; Size=M|L; State=Default|Pressed|Disabled|Hover  
- Қасиеттер: Label (TEXT)="Button"; Show Icon Left (BOOL)=false; Icon Left (SWAP)=Actions / Plus; Show Icon Right (BOOL)=false; Icon Right (SWAP)=Arrows / Chevron Right

## Input

- Key: `5a856ff14780976849e2b24891e4d5271b6ec80f` (SET)  
- Node id: `7:66`  
- Қашан: Бір жолды мәтін енгізу. Іздеу өрісі: Show Label=false, Show Helper=false, Show Icon Left=true + Actions / Search. Success — мән қабылданды (промокод, тексерілген код): жиек пен helper `status/success`, helper мәтінін өзің жаз.  
- Варианттар: Size=M|L; State=Default|Focus|Error|Success|Disabled|Hover  
- Қасиеттер: Label (TEXT)="Label"; Value (TEXT)="Placeholder"; Helper (TEXT)="Helper text"; Show Label (BOOL)=true; Show Helper (BOOL)=true; Show Icon Left (BOOL)=false; Icon Left (SWAP)=Form / Mail; Placeholder (TEXT)="Іздеу"; Show Value (BOOL)=true; Show Placeholder (BOOL)=false  
- Мән мен placeholder: Value — енгізілген мән, `text/primary`. Бос өріс: Show Value=false, Show Placeholder=true, мәтінді Placeholder-ге жаз (`text/secondary`). Placeholder мәтінін Value-ге жазба: ол енгізілген мән сияқты қара көрінеді.

## Avatar

- Key: `4cf4d1e37668a36162c05fd279295f5015923abc` (SET)  
- Node id: `8:20`  
- Қашан: S 32 тізім, M 48 карточка, L 80 профиль.  
- Варианттар: Size=S|M|L; Type=Initials|Image  
- Қасиеттер: Initials (TEXT)="AK"; Icon (SWAP)=Social / User

## SkillTag

- Key: `a3fa24ed5a6b92e025ee86b40eea9313174712ac` (SET)  
- Node id: `8:39`  
- Қашан: Teach = үйретемін, Learn = үйренемін, Neutral = санат/деңгей. Биіктігі 24: тап-зона 44-ке жетпейді (ашық мәселе).  
- Варианттар: Variant=Teach|Learn|Neutral  
- Қасиеттер: Label (TEXT)="Guitar"; Show Icon (BOOL)=true; Icon (SWAP)=Learning / Music

## StatusBadge

- Key: `35287be32d1a8c707b1f9ebfed0c09437088e6c8` (SET)  
- Node id: `8:46`  
- Қашан: Swap сұрауының күйі.  
- Варианттар: Status=Pending|Accepted|Declined  
- Қасиеттер: (мәтін қасиеті жоқ: мәтін instance ішінде өзгертіледі)

## Switch

- Key: `ee88aec5e7f1fc3a85d60d8455638e2927a49e7a` (SET)  
- Node id: `33:89`  
- Қашан: Қосу-өшіру. Әдетте ListItem ішінде.  
- Варианттар: Selected=On|Off  
- Қасиеттер: —

## RatingStars

- Key: `a2defe81a1f24e46e9396f0f3d5eeaf3ee3dc1e2` (SET)  
- Node id: `34:121`  
- Қашан: Рейтинг көрсету/таңдау.  
- Варианттар: Value=0|1|2|3|4|5  
- Қасиеттер: —

## Spinner

- Key: `dc696ce94993b52a1cb75165159df11ccb1b884b` (COMPONENT)  
- Node id: `34:2`  
- Қашан: Жүктелу индикаторы. ResultState Loading ішінде.  
- Варианттар: —  
- Қасиеттер: —

## PageDots

- Key: `5dc7f368cc2cec5c983c2481ef3fe7e6e9d240a2` (SET)  
- Node id: `35:14`  
- Қашан: Онбординг көрсеткіші.  
- Варианттар: Step=1|2|3  
- Қасиеттер: —

## ListItem

- Key: `88b85a2c8b1d46cd87d7cc69ea3e1f337a231b10` (SET)  
- Node id: `33:196`  
- Қашан: Баптау, хабарландыру, чат, төлем әдісі. Chevron — өту, Switch — баптау, Check — таңдалған, Dot — оқылмаған.  
- Варианттар: Leading=Icon|Avatar; Trailing=None|Chevron|Switch On|Switch Off|Check|Dot  
- Қасиеттер: Title (TEXT)="Тақырып"; Subtitle (TEXT)="Қосымша сипаттама"; Show Subtitle (BOOL)=true; Icon (SWAP)=Social / Bell (тек Leading=Icon); Show Progress (BOOL)=false — subtitle астында ProgressBar, оның Value-і ListItem instance-ында ашық (nested `progress` instance: `setProperties({Value:"40"})`)

## ProgressBar

- Key: `c55280dc5d9d845946a2436b756231bf7304ec70` (SET)  
- Node id: `77:44`  
- Қашан: Курстың/сабақтың өтілген бөлігі (Менің оқуым). Тізімде жеке қойма — ListItem Show Progress қолдан. Белгісіз жүктелу үшін Spinner.  
- Варианттар: Value=0|5|10|…|100 (5% қадам; мәнді 5-ке дөңгелекте, мысалы 5/15 → 35)  
- Қасиеттер: — (ені FILL қой, толтыру SCALE шектеуімен пайызды сақтайды; биіктігі `space/8`)

## VideoPlayer

- Key: `c46355af9f1ce5bf0408b241bee6d70f24455bf5` (SET)  
- Node id: `86:39`  
- Қашан: Сабақ видеосы (Сабақ экраны). Ені FILL, экран 16:9 бекітілген — биіктікті қолмен өзгертпе. Видеосыз мұқаба үшін CourseCard cover.  
- Экран фоны `surface/sunken`. Dark-та Play батырмасы мен фон контрасты 2,7:1 (Light 5,19:1); батырманы ақ Play белгісі таныстырады (5,7:1), WCAG 1.4.11 бойынша жеткілікті.  
- Варианттар: State=Paused|Playing|Loading. Paused ↔ Playing басқанда ауысады (компонент ішінде ON_CLICK → CHANGE_TO, Smart Animate 0.2 с). Playing-те ортада батырма жоқ, басқаруда Learning / Pause. Басқару жолағы: Play/Pause, Time, progress, Actions / Volume, Actions / Fullscreen (иконка 20 px, әрқайсысы `control/m` өлшемді басу аймағында: `play-button`/`pause-button`, `volume-button`, `fullscreen-button` — mobile 44, desktop 40).  
- Қасиеттер: Time (TEXT)="00:00 / 12:00"; ішкі `progress` (ProgressBar, Value ашық — Time-ға сай қой)

## ReviewCard

- Key: `c71c13072be50ffcbfadfa2561cd61b10bf472f7` (COMPONENT)  
- Node id: `34:122`  
- Қашан: Бір пікір. Рейтингті instance ішіндегі "rating" қабатын RatingStars Value=… етіп ауыстыр.  
- Варианттар: —  
- Қасиеттер: Name (TEXT); Time (TEXT); Text (TEXT)

## ProfileCard

- Key: `f27f339ef2937e654b692dd5df4adb9f22c5eee4` (SET)  
- Node id: `17:138`  
- Қашан: Адам карточкасы. Hover тек desktop.  
- Варианттар: State=Default|Hover|Pressed  
- Қасиеттер: Name (TEXT); Meta (TEXT); Rating (TEXT); Show Action (BOOL)=true

## CourseCard

- Key: `2294f52aa90bce0aaf5d44632c170c55105dee22` (SET)  
- Node id: `18:180`  
- Қашан: Курс карточкасы. Қатарда биіктігін FILL қойсаң, бос орынды meta алады да, баға мен батырма карточканың түбіне тартылады.  
- Варианттар: State=Default|Hover|Pressed  
- Қасиеттер: Title (TEXT); Author (TEXT); Lessons (TEXT); Rating (TEXT); Price (TEXT)

## SwapRequestCard

- Key: `c731bc0631b8cad67ea1793d0ad4ce1468f2c6de` (SET)  
- Node id: `18:397`  
- Қашан: Pending+Incoming: Бас тарту/Қабылдау; Pending+Outgoing: болдырмау; Accepted: чатқа өту; Declined: әрекетсіз.  
- Варианттар: Status=Pending|Accepted|Declined; Direction=Incoming|Outgoing  
- Қасиеттер: Name (TEXT); Time (TEXT); Message (TEXT)

## TabBar

- Key: `d55de8587ae76a2b38bcd92c20f31656d554675f` (SET)  
- Node id: `19:198`  
- Қашан: Тек MOBILE негізгі навигация. Экранның ең астында, ені FILL.  
- Варианттар: Active=Home|Swap|Courses|Chat|Profile  
- Қасиеттер: —

## TabItem

- Key: `5f726b42b03a0f5dd0e47d08dc49a2c2bdb1e8e1` (SET)  
- Node id: `19:12`  
- Қашан: TabBar ішіндегі элемент. Жеке қолданба.  
- Варианттар: State=Default|Active  
- Қасиеттер: Icon (SWAP); Label (TEXT)

## Header

- Key: `6a97278e282ba3d379be80fbe79206185e370737` (COMPONENT)  
- Node id: `19:199`  
- Қашан: Тек MOBILE экран тақырыбы. Ішкі экранда Show Back.  
- Варианттар: —  
- Қасиеттер: Title (TEXT); Show Back (BOOL)=true; Show Action (BOOL)=true; Action Icon (SWAP)=Actions / More

## NavLink

- Key: `a5822ea8a6a7bf94a3fa8a72eef88855f01ee7bb` (SET)  
- Node id: `48:16`  
- Қашан: NavBar ішіндегі сілтеме.  
- Варианттар: State=Default|Hover|Active  
- Қасиеттер: Label (TEXT)

## NavBar

- Key: `bd66f91fb54cdc6c5ceae35fe7161306b024418e` (SET)  
- Node id: `48:164`  
- Қашан: Тек DESKTOP жоғарғы навигация (ені 1440, FILL).  
- Варианттар: Active=Home|Swap|Courses|Chat|Profile  
- Қасиеттер: —

## SegmentedControl

- Key: `da13554d21ae24ff4ba6c5aec7a0832a6003326d` (SET)  
- Node id: `22:126`  
- Қашан: Екі бөлімді ауыстырғыш. Ені FILL (desktop-та size/sidebar).  
- Варианттар: Selected=First|Second  
- Қасиеттер: Option 1 (TEXT)="Кіріс"; Option 2 (TEXT)="Шығыс"

## Modal

- Key: `ea785e21ce8416c04ee179e9da7a66ba0b1edfab` (SET)  
- Node id: `20:88`  
- Қашан: Dialog — растау, Sheet — таңдау/форма. Scrim экранда жеке қойылады. Батырма мәтіндері instance ішінде.  
- Варианттар: Layout=Dialog|Sheet; Actions=Two|One  
- Қасиеттер: Title (TEXT); Body (TEXT); Show Close (BOOL)=true

## ResultState

- Key: `11c28378fb75cf3cc91d4f1e6ed56223776a5e17` (SET)  
- Node id: `34:24`  
- Қашан: Толық экранды нәтиже. Мәтінді ӘР instance-та орнат (әдепкі бәріне ортақ).  
- Варианттар: Type=Success|Loading|Error  
- Қасиеттер: Title (TEXT); Body (TEXT)

## OnboardingSlide

- Key: `daa2961aa4827877ffd0e205f38000ac0ee3f447` (COMPONENT)  
- Node id: `35:15`  
- Қашан: Онбординг слайды. PageDots-пен бірге.  
- Варианттар: —  
- Қасиеттер: Title (TEXT); Body (TEXT); Icon (SWAP)

## MessageBubble

- Key: `a9e69d52acade4452801df8dd949c073990de482` (SET)  
- Node id: `99:5064`  
- Қашан: Чат диалогындағы хабарлама. Incoming — сол жақта (surface/card + border/default), Outgoing — оң жақта (accent/default, text/on-accent). Ені FILL қой: көпіршік мәтінге сай кішірейеді, ең үлкен ені `size/bubble-max` (Platform: Mobile 280, Desktop 480).  
- Варианттар: Direction=Incoming|Outgoing  
- Қасиеттер: Text (TEXT); Time (TEXT)

## DatePicker

- Key: `82ddeb44d3a13cbfaf9499f91ec272e27eeec28f` (SET)  
- Node id: `111:5864`  
- Варианттар: Surface=Card|None. Card — өз карточкасы (surface/card, border/default, radius/16, padding space/8 × space/12). None — фонсыз, жиексіз, padding 0: карточканың не панельдің ішінде қолдан (карточка ішінде карточка болмасын).  
- Қашан: Ай күнтізбесінен күн таңдау (сабақ жоспарлау). Ені FILL (mobile 328, ұяшық 44×44; desktop ұяшық биіктігі 40). Апта дүйсенбіден басталады (Дс…Жс).  
- Қасиеттер: Month (TEXT)="Желтоқсан 2026"  
- Ішінде: header (prev — Arrows / Chevron Left, next — Arrows / Chevron Right, басу аймағы `control/m`), weekdays, days (5 апта × 7 DateCell). Басқа айға: Month мәтінін және әр DateCell-дің Day/State-ін өзгерт; 6 апталық айға бір қатар қос (week 5 клоны).

## DateCell

- Key: `80d548564d28b6c4306e44b729115c5048e6cb83` (SET)  
- Node id: `110:21`  
- Қашан: Тек DatePicker ішінде. Бір күнтізбеде бір Selected.  
- Варианттар: State=Default|Hover|Today|Selected|Disabled|Empty. Hover — тек desktop. Default → Hover (ON_HOVER), Default/Hover/Today → Selected (ON_CLICK), CHANGE_TO, Smart Animate 0.2 с.  
- Қасиеттер: Day (TEXT)="5"  
- Түстер: Selected — `accent/default` + `text/on-accent`; Today — `accent/default` жиек + `text/accent`; Hover — `accent/subtle`; Disabled — `text/disabled`; Empty — мәтінсіз.

## Textarea

- Key: `a08d170dd6ff626af6acdda0b20dff27ca637842` (SET)  
- Node id: `114:58`  
- Қашан: Көп жолды мәтін — пікір, чат хабарламасы, сабақ ескертпесі, профиль сипаттамасы. Ені FILL; өріс мәтінге қарай биіктейді, ең кемі `size/textarea-min` (96, 3 жол). Бір жолды мән үшін — Input.  
- Варианттар: Rows=3|1; State=Default|Hover|Focus|Error|Success|Disabled. Rows=3 — әдепкі, өрістің min биіктігі `size/textarea-min` (96). Rows=1 — min `control/m` (mobile 44, desktop 40), padding `space/8`, мәтін ортада: бір жолдан басталып, мәтінге қарай өседі (чат өрісі). Hover — тек desktop. Default → Hover (ON_HOVER), Default/Hover → Focus (ON_CLICK), әр Rows ішінде.  
- Қасиеттер: Label (TEXT)="Пікір"; Value (TEXT); Placeholder (TEXT)="Пікіріңізді жазыңыз"; Helper (TEXT)="Кемінде 20 таңба"; Counter (TEXT)="78 / 500"; Show Label, Show Helper, Show Counter, Show Footer, Show Value (BOOL)=true; Show Placeholder (BOOL)=false  
- Show Footer=false — Helper мен Counter жолын толық алып тастайды (чат өрісі). Тек Show Helper/Counter=false қойсаң, бос footer орын алып қалады.  
- Бос өріс: Show Value=false, Show Placeholder=true, Counter="0 / 500". Жиек түстері Input-пен бірдей (border/strong, Focus — accent, Error — status/error, Success — status/success).

## Checkbox

- Key: `93b509839cb9f57d2e752adbe0054baae18242cd` (SET)  
- Node id: `119:51`  
- Қашан: Бірнеше нұсқаны таңдау (сүзгі: онлайн, деңгей, санат), келісім белгісі. Бірден күшіне енетін баптау — ListItem Switch; бір ғана таңдау — ListItem Trailing=Check. Ені FILL (компонент 320), жапсырма жолға бөлінеді; бүкіл жол басылады, min-height `control/m`.  
- Варианттар: Checked=Off|On|Indeterminate; State=Default|Hover|Disabled. Hover — тек desktop. Басқанда On↔Off (Indeterminate → Off), CHANGE_TO, Smart Animate 0.2 с.  
- Қасиеттер: Label (TEXT)="Онлайн сабақтар"; Show Label (BOOL)=true  
- Қорап: `size/checkbox` (20), `radius/4`. Off — `surface/card` + `border/strong` 1.5; On/Indeterminate — `accent/default` + Actions / Check | Actions / Minus (Icon Context=OnAccent); Disabled — `surface/sunken`/`text/disabled`. Контраст (жиек/фон): Light 4.8:1, Dark 3.7:1; accent Dark 3.4:1.

## Toast

- Key: `40737d622aeda8d2bea4ab991413c8a98b30fb6d` (SET)  
- Node id: `121:36`  
- Қашан: Әрекеттен кейінгі қысқа хабар (сақталды, жіберілді, қате). Mobile: экран астында, TabBar не бекітілген панель үстінде, ені FILL, шеттен `layout/page-padding`. Desktop: оң жақ төменгі бұрыш, ені `size/form`. Бір уақытта бір toast. Шешім/растау — Modal; толық экранды нәтиже — ResultState.  
- Варианттар: Type=Success|Error|Info  
- Қасиеттер: Message (TEXT)="Сабақ жоспарланды"; Action (TEXT)="Болдырмау"; Show Action (BOOL)=true; Show Close (BOOL)=true  
- Анатомия: icon (`size/avatar-s` шеңбер: `status/success-subtle` | `status/error-subtle` | `accent/subtle`; Icon Context Success | Error | Accent; Actions / Check | Actions / Alert | Social / Bell) → Message (Body/S, жолға бөлінеді) → Action (Label/M, `text/accent`) → close (Actions / Close, басу аймағы `control/m`). Фон `surface/card`, `border/default`, `radius/16`, көлеңке Elevation/Card hover.  

## Radio

- Key: `b11fe40b75f76cb0723b7ce5145bf0584dc06f9c` (SET)  
- Node id: `125:25`  
- Қашан: Топтан бір ғана нұсқа (төлем әдісі, сабақ форматы, деңгей), 2–5 нұсқа, бәрі көрініп тұрады. Бірнеше таңдау — Checkbox; тізім жолында — ListItem Trailing=Check. Ені FILL (компонент 320), жапсырма жолға бөлінеді; бүкіл жол басылады, min-height `control/m`.  
- Варианттар: Selected=Off|On; State=Default|Hover|Disabled. Hover — тек desktop. Off → On (ON_CLICK), hover CHANGE_TO, Smart Animate 0.2 с. Топтағы басқа нұсқаны экранда өзің Off ет (prototype оны автоматты өшірмейді).  
- Қасиеттер: Label (TEXT)="Visa •••• 4242"; Show Label (BOOL)=true; Icon (SWAP)=Nav / Shop; Show Icon (BOOL)=false; Description (TEXT)="Мерзімі 08/28"; Show Description (BOOL)=false  
- Icon: `size/icon-circle` шеңбер, `accent/subtle` (Disabled — `surface/sunken`), Icon Context=Accent. Description — Body/S, `text/secondary`, Label астында.  
- Шеңбер: `size/checkbox` (20), `radius/full`, жиек 1.5. Off — `surface/card` + `border/strong`; On — `accent/default` жиек + dot (`size/radio-dot` 8, `accent/default`); Hover — `accent/subtle` фон; Disabled — `surface/sunken` + `border/default`, dot `text/disabled`.
