---
name: skillswap-design
description: "v0.18.0 — SkillSwap платформасының Figma дизайн-жүйесі: 32 компонент (Button, Input, Textarea, Checkbox, Radio, Toast, карточкалар, TabBar/NavBar, Modal, ListItem, ProgressBar, VideoPlayer, MessageBubble, DatePicker, ResultState…), Theme (Light/Dark) және Platform (Mobile/Desktop) модалары, токендер, иконкалар. Use when building any screen, form, list, card, modal, onboarding, profile, course, swap request, checkout, settings or mobile/desktop layout in the SkillSwap Figma file or any file that uses its library; when choosing a component, color, size, icon or token; when reviewing a mockup for consistency or adding hover/prototype interactions. Экран, форма, профиль, курс, айырбас сұрауы, төлем, баптау, мобильді не desktop макет жасағанда, компонент не токен таңдағанда қолдан. Собери экран SkillSwap в Figma."
---
# SkillSwap дизайн-жүйесі: макетті қалай жинау керек

Өнім: дағдыларды айырбастау (гитара ↔ ағылшын) және курс сату. Негізгі экрандар мен қолданушылар: `docs/PRODUCT.md`.
Файл-көзі: **SkillSwap Design System**, fileKey `wovPgJOJ5aBCrXk2lVTO3q`. Кітапхана жарияланған және макет файлында қосулы болуы керек (Assets → Libraries). Иконкалар да сол файлда (Icons беті).

## Скилл құрылымы

| Справочник | Ішінде | Қашан ашу |
|---|---|---|
| references/keys.md | 23 компоненттің key-і, қасиеттері, варианттары, импорт коды | Компонент қойғанда |
| references/tokens.md | Түс, шегініс, радиус, өлшем, мәтін стилі, мода, key-лер | Түс, өлшем, шегініс бергенде |
| references/icons.md | 32 иконка, key-лер, түс беру ережесі | Иконка қойғанда |
| references/changelog.md | Нұсқалар тарихы | Жаңа нұсқа жазғанда |

## Темір ережелер

1. **Алдымен жүйе компоненті.** Жүйеде бар нәрсені `keys.md` key-імен импорттап instance ет. Фреймнен компонентті қайта сызба.
2. **Detach жасама.** Күй не вариант жетпесе, мұны айт және ең жақынын ұсын.
3. **Шикі мән жоқ.** Түс тек Theme айнымалысымен. Шегініс/gap `space/*` не `layout/*`. Радиус `radius/*`. Өлшем `size/*` не `control/*`. Мәтін тек стильмен (Heading, Body, Label, Caption).
4. **Тема мен платформа — мода.** Түбірлік фреймге Theme (Light/Dark) және Platform (Mobile/Desktop) модасын қой. Бөлек Dark не Desktop макет жасама. Icon Context модасын компоненттер өзі қояды.
5. **Иконка тек Icons бетінен**, `Категория / Аты`, бір стиль. Түсін қолмен берме (icons.md).
6. **Бір қатарда бір өлшемді контрол.** Mobile-да Button/Input M = 44, формаларда L = 52. Desktop-та M = 40, L = 48. Биіктік Platform модасынан келеді.
7. **Тап-зона ≥ 44 (mobile).** SkillTag 24 px, сондықтан оны таңдалатын чип ретінде қолдансаң, мұны ескерт (ашық мәселе).
8. **Hover тек desktop.** Hover күйі Mobile макетте қолданылмайды.
9. **Мәтін қимайды.** Қазақша/орысша мәтін ұзын болады: мәтін жолдарға бөлінуі керек. Баға мен сан бөлінбейтін бос орынмен (U+00A0): `5\u00A0000\u00A0₸`.
10. **sandbox пен Archive беттері үлгі емес.** Олардан компонент алма.

## Каталог: не қашан алу

| Тапсырма | Компонент | Әдепкі |
|---|---|---|
| Экранның басты әрекеті | Button | Variant=Primary, Size=M (формада L) |
| Қосымша әрекет / үшінші деңгей | Button | Secondary / Ghost |
| Мәтін енгізу, іздеу | Input | Size=M, State=Default (қате — Error, қабылданды — Success); бос өрісте Show Placeholder=true, Show Value=false |
| Көп жолды мәтін (пікір, хабарлама, ескертпе) | Textarea | Rows=3 (чат өрісі — Rows=1), State=Default; бос өрісте Show Placeholder=true, Show Value=false |
| Адам бейнесі | Avatar | Size=M, Type=Initials |
| Дағды белгісі | SkillTag | Teach (үйретемін), Learn (үйренемін), Neutral |
| Swap сұрауының күйі | StatusBadge | Pending / Accepted / Declined |
| Бірнеше нұсқаны таңдау (сүзгі, келісім) | Checkbox | Checked=Off/On (жартылай — Indeterminate), State=Default; ені FILL |
| Топтан бір нұсқа таңдау (төлем әдісі, формат), 2–5 нұсқа | Radio | Selected=On (біреуі) / Off, State=Default; ені FILL; төлем әдісінде Show Icon=true, қосымша мәлімет — Description |
| Қосу-өшіру баптау | ListItem (Switch On/Off) | Leading=Icon |
| Тізім жолы (баптау, хабарландыру, чат, төлем әдісі) | ListItem | Trailing=Chevron / None / Check / Dot |
| Рейтинг | RatingStars | Value=5 |
| Күн таңдау (күнтізбе) | DatePicker | Surface=Card (карточка/панель ішінде — None); Month; ішінде DateCell State=Today / Selected / Disabled, ені FILL |
| 2–3 жақын күн не уақыт таңдау | ListItem (Leading=Icon: Learning / Calendar не Clock) | таңдалғаны Trailing=Check, қалғаны None |
| Чат хабарламасы | MessageBubble | Direction=Incoming / Outgoing, ені FILL |
| Сабақ видеосы | VideoPlayer | State=Paused (Playing, Loading), ені FILL |
| Курс прогресі | ListItem (Show Progress=true) не ProgressBar | Value=0…100, 5% қадам |
| Пікір | ReviewCard | — |
| Адам карточкасы | ProfileCard | State=Default |
| Курс карточкасы | CourseCard | State=Default |
| Swap сұрауы | SwapRequestCard | Status, Direction |
| Екі бөлімді ауыстыру | SegmentedControl | Selected=First |
| Mobile негізгі навигация | TabBar | Active=… |
| Mobile экран тақырыбы | Header | Show Back=true |
| Desktop навигация | NavBar | Active=… |
| Растау / хабарлама | Modal | Layout=Dialog |
| Әрекеттен кейінгі қысқа хабар (сақталды, жіберілді, қате) | Toast | Type=Success / Error / Info; mobile — ені FILL, панель үстінде; desktop — оң жақ төменгі бұрыш, ені `size/form` |
| Таңдау, форма (төменнен) | Modal | Layout=Sheet |
| Толық экранды нәтиже (сәтті, қате, жүктелу) | ResultState | Type=Success / Error / Loading |
| Онбординг | OnboardingSlide + PageDots | Step=1…3 |
| Жүктелу индикаторы | Spinner (ResultState ішінде) | — |

## Жүйеде жоқ нәрсе

Жетпейтін компонентті фреймнен жинама. Не жетпейтінін атап, ең жақынын ұсын. Қазір жоқ: dropdown/select, кесте, таңдалған/таңдалмаған чип күйі (уақытша: Teach = таңдалған, Neutral = таңдалмаған), Settings/Heart/Eye иконкалары.

## Экран құрылымы

**Mobile (360):** түбірлік фрейм (Light, Mobile) → Header → content (padding `layout/page-padding`, gap `space/16`) → TabBar (негізгі экрандар). Ұзын контентте content биіктігін **Hug** ет (Fill емес), әйтпесе контент қиылады.

**Desktop (1440):** түбірлік фрейм (Light, Desktop) → NavBar (FILL) → main (padding `layout/page-padding`) → content (ені `size/content-max` = 1200, gap `space/24`). Бүйір панель `size/sidebar`, оң жақ панель `size/aside`, кіру формасы `size/form`, тар баған `size/narrow`. Карточкаларды қатарға FILL ені және `space/24` gap-пен қой.

**Бекітілген төменгі панель (mobile: Сатып алу, Checkout, Жіберу):** түбірлік фрейм биіктігі 800 FIXED, `clipsContent=true`, `overflowDirection="VERTICAL"` (контент Hug, вьюпорт ішінде айналады). Панель түбірдің **соңғы** баласы: `layoutPositioning="ABSOLUTE"`, ені экранға тең, `y = 800 − биіктігі`, `constraints={horizontal:"STRETCH", vertical:"MAX"}`, ал түбірге `numberOfFixedChildren = 1`. Панельдің орнына ағымда `buy-bar-spacer` қой: auto-layout, `fills=[]`, padding top/bottom `layout/page-padding`, ішінде биіктігі `control/l` мөлдір тіктөртбұрыш. Spacer болмаса, айналдыру соңында соңғы блокты панель жабады. Canvas-та тек 800 px көрінеді, толық айналым Present режимінде. TabBar-ы бар негізгі экрандарда бұл үлгіні қолданба: оларда Hug ережесі қалады.

**Чат диалогы:** Header (Show Back, Action Icon = Learning / Calendar — сабақ жоспарлау) → content (gap `space/8`): күн бөлгіші (Caption, `text/secondary`, ортада) + MessageBubble (FILL). Хабар жазу жолағы — «Бекітілген төменгі панель» үлгісімен: Input M (Show Label/Helper=false) FILL + Button Primary M «Жіберу» (Icon Right = Actions / Send); spacer биіктігі `control/m`. Desktop: Chats экранының `chat-pane` бағаны FILL, ішінде header (Avatar S + H3 + Secondary «Сабақ жоспарлау»), messages, composer. Хабар өрісін көп жолды етуге болады: Textarea Rows=1 (Show Label=false, Show Footer=false, Show Placeholder=true): бір жолдан басталып, мәтінге қарай өседі; Жіберу батырмасы төменгі шетке тураланады (composer counterAxisAlign=MAX), spacer биіктігі `control/m`.

**Сабақ жоспарлау (күн мен уақыт таңдау):** күнді кең ауқымнан таңдау керек болса — DatePicker (бір Selected, өткен күндер Disabled, бүгін Today); 2–3 жақын күн болса — бөлімдерге бөлінген ListItem тізімі. Баптаулар үлгісі: бөлім тақырыбы (КІММЕН, КҮН, УАҚЫТ, ФОРМАТ) → ListItem. Кіммен: Leading=Avatar. Күн: Learning / Calendar, 3 жақын күн, Subtitle «Ертең». Уақыт: Learning / Clock, «18:00 – 18:45» (сызықша U+2013). Таңдалғаны — Trailing=Check, қалғаны — None (радиотоп сияқты: бір бөлімде бір Check). Формат: Trailing=Switch On. Ескертпе: Input (Show Placeholder=true). Mobile-да «Жоспарлау» батырмасы бекітілген төменгі панельде, desktop-та карточка соңында (Ghost «Бас тарту» + Primary). Нәтиже: ResultState Success, Body-да күн, уақыт және адам.

**Модал:** экранның көшірмесінің үстіне scrim (`text/primary`, 50% мөлдірлік, absolute, бүкіл экран) және Modal instance (absolute). Overlay параметрлері plugin API-да оқуға ғана, сондықтан жеке экран жасалады.

**Нәтиже/жүктелу:** ResultState-тың Title/Body мәтінін әрбір instance-та өзің орнат (әдепкі мән барлық вариантқа ортақ).

## Prototype және анимация

- Hover/Pressed анимациясы компоненттің ішінде (Button, Input, ProfileCard, CourseCard, NavLink): `ON_HOVER`/`ON_PRESS` → `CHANGE_TO`, Smart Animate 0.2 с. Экрандарда қайта жазба.
- Экранға байланыс: `node.setReactionsAsync([{trigger:{type:"ON_CLICK"}, actions:[{type:"NODE", destinationId, navigation:"NAVIGATE", transition:{type:"SMART_ANIMATE", easing:{type:"EASE_IN_AND_OUT"}, duration:0.3}, preserveScrollPosition:false}]}])`.
- Loading экраны: триггер `{type:"AFTER_TIMEOUT", timeout:2}`.
- Экранның өзіне өзі сілтеме жасауға болмайды (Figma қабылдамайды).
- Батырманы атына емес, ішіндегі `label` мәтініне қарап тап (nested instance-тарда ат бірдей).

## Figma API нюанстары (тәжірибеден)

- `resize()` sizing mode-ты FIXED-ке қайтарады. Auto-layout компонентте `resize` кейін `primaryAxisSizingMode = "AUTO"` қой.
- `figma.createAutoLayout()` әдепкіде ақ fill береді. Fill керек емес болса `fills = []`.
- Variant ішіндегі `clone()` жиынтыққа түспейді. Клонды `componentSet.appendChild()` қылып, қасиет байланыстарын (`componentPropertyReferences`) қайта орнат.
- Жасырын (visible=false) instance ішкі қабаттарын `findAll` көрсетпейді. Иконкаларды түсті мода арқылы бер.
- Hug ата-анадағы `FILL` балалар биіктікті 800/900-де қатырады. Ұзын экранда контентті Hug ет.
- `scrollBehavior` қасиеті plugin API-да жоқ: бекітуді тек `numberOfFixedChildren` береді, ол түбірдің соңғы N баласына әсер етеді.
- Бір скрипттегі қате барлық өзгерісті кері қайтарады (транзакция).
- **Кітапхана файлының өзінде** (fileKey `wovPgJOJ5aBCrXk2lVTO3q`) `importComponent…ByKeyAsync` жергілікті компонентті емес, оның жарияланған көшірмесін әкеледі: жарияланбаған жаңа қасиеттер көрінбейді. Онда жергілікті node id-мен ал (`getNodeByIdAsync`), не бар экраннан клондап ал. Басқа файлдарда key-мен импорт дұрыс.
- Жасырын балалар `findOne`/`findAll`-да көрінбейді: ProgressBar Value=0-де `fill` жасырын.
- Экранда мәтін қасиеттерін `Object.keys(inst.componentProperties).find(k => k.startsWith("Label#"))` арқылы тап.

## Жұмыс тәртібі

1. Экран түрін таңда (mobile/desktop), түбірлік фреймге Theme және Platform модасын қой.
2. Каталогтан компонентті ал, key-ін `keys.md` ішінен тап, импорттап instance ет.
3. Түс/өлшем/шегіністі `tokens.md` айнымалыларымен бер, мәтінді стильмен.
4. Жинап біткен соң скриншот ал, шикі мән мен detach жоқ екенін тексер, ұзын мәтінмен және Dark режимінде көр.
5. Prototype керек болса, байланыстар мен hover-ді жоғарыдағы ережемен орнат.
