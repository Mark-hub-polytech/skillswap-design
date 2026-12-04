# Changelog

## 0.18.0
- **Radio:** жаңа қасиеттер Icon (SWAP, Nav / Shop), Show Icon, Description, Show Description (әдепкі өшік — бар instance-тар өзгермейді).
- Key screens: Checkout (mobile, desktop) төлем әдістері ListItem орнына Radio тобы (иконкамен, Visa — «Мерзімі 08/28»).

## 0.17.0
- Жаңа компонент **Radio** (32-ші): Selected=Off|On × State=Default|Hover|Disabled; Label, Show Label; ені 320 (FILL), жапсырма жолға бөлінеді; басқанда Off→On. Жеке беті және Docs.
- Жаңа токен `size/radio-dot` = 8 (Size). `size/checkbox` енді Radio шеңберіне де қолданылады.
- SKILL.md: каталогқа Radio; «жоқ» тізімінен radio алынды.
- Key screens: чатта хабар жіберу қатесі (Toast Error, «Қайталау») және жіберілген күй экрандары (mobile, desktop).

## 0.16.1
- Жаңа иконка **Actions / Alert** (шеңбер + леп белгісі). Барлығы 32.
- **Toast:** Error түрінде иконка Actions / Close орнына Actions / Alert (жабу батырмасымен шатаспайды).

## 0.16.0
- Жаңа компонент **Toast** (31-ші): Type=Success|Error|Info; Message, Action, Show Action, Show Close; ені 328 (FILL), хабар жолға бөлінеді; Elevation/Card hover көлеңкесі. Жеке беті және Docs.
- SKILL.md: каталогқа Toast; «жоқ» тізімінен toast алынды.
- Key screens: Desktop Matches / Send proposal сүзгісінде «Тек онлайн» Switch орнына Checkbox топтары (Формат, Деңгей).

## 0.15.0
- Жаңа компонент **Checkbox** (30-шы): Checked=Off|On|Indeterminate × State=Default|Hover|Disabled; Label, Show Label; ені 320 (FILL), жапсырма жолға бөлінеді; басқанда On↔Off. Жеке беті және Docs.
- Жаңа токендер: `radius/4` = 4 (Radius), `size/checkbox` = 20 (Size).
- Жаңа иконка **Actions / Minus** (Indeterminate үшін). Барлығы 31.
- SKILL.md: каталогқа Checkbox; «жоқ» тізімінен checkbox алынды.

## 0.14.0
- **Textarea:** жаңа вариант осі Rows=3|1 (12 вариант). Rows=1 — min `control/m`, padding `space/8`, бір жолдан басталып өседі. Әдепкі Rows=3, бар instance-тар өзгермейді.
- Key screens: чат өрісі (mobile, desktop) Rows=1; mobile panel 77 px-ке қайтты, spacer `control/m`.
- SKILL.md: чат үлгісінде Rows=1.

## 0.13.1
- **Textarea:** жаңа қасиет Show Footer (BOOL, true) — Helper мен Counter жолын толық жасырады.
- Key screens: «Пікір жазу», «Сабақ жоспарлау» (Ескертпе) және чат (mobile, desktop) өрістері Textarea-ға ауыстырылды.
- SKILL.md: чат үлгісінде Textarea баптауы (Show Footer=false, батырма төменде, spacer `size/textarea-min`).

## 0.13.0
- Жаңа компонент **Textarea** (29-шы): State=Default|Hover|Focus|Error|Success|Disabled; Label, Value, Placeholder, Helper, Counter; Show Label/Helper/Counter/Value/Placeholder. Өріс HUG, min `size/textarea-min`; жиек layout-қа кірмейді (Focus-та биіктік секірмейді). Жеке беті және Docs.
- Жаңа токен `size/textarea-min` = 96 (Size, WIDTH_HEIGHT, `var(--size-textarea-min)`).
- **Input:** `placeholder` қабаты енді өріс енін толтырады (бұрын 143 px-ке бекітілген еді, ұзын placeholder қиылатын).
- SKILL.md: каталогқа Textarea; «жоқ» тізімінен textarea алынды; чат үлгісінде көп жолды өріс.

## 0.12.0
- **DatePicker** енді COMPONENT_SET: Surface=Card|None. None — фонсыз, жиексіз, padding 0 (карточка ішінде). Key өзгерді: `82ddeb44d3a13cbfaf9499f91ec272e27eeec28f` (бұрынғы `2f4b66fd…` — енді Surface=Card варианты).
- Key screens: «Сабақ жоспарлау» экрандарында күн тізімі DatePicker-мен ауыстырылды (mobile — Card, desktop — None).

## 0.11.0
- Жаңа компоненттер **DatePicker** (Month; 5×7 тор, апта дүйсенбіден) және **DateCell** (State=Default|Hover|Today|Selected|Disabled|Empty, Day); ұяшық басу аймағы `control/m`; жеке беті және Docs. Барлығы 28 компонент.
- Жаңа иконка **Arrows / Chevron Left** (Chevron Right айнасы). Барлығы 30.
- SKILL.md: каталогқа «Күн таңдау (күнтізбе)» жолы; «Сабақ жоспарлау» үлгісінде DatePicker пен ListItem тізімін қашан қолдану.

## 0.10.1
- SKILL.md: «Сабақ жоспарлау» үлгісі (күн мен уақыт ListItem тізімімен: Calendar/Clock, Trailing=Check таңдалғаны) және каталогқа «Күн / уақыт таңдау» жолы.
- Key screens: Schedule lesson және Lesson scheduled (mobile, desktop); чаттан «Сабақ жоспарлау» арқылы өту.

## 0.10.0
- **Input:** енгізілген мән енді `text/primary` (бұрын placeholder сияқты сұр еді). Жаңа қасиеттер: Placeholder (TEXT), Show Value (BOOL, true), Show Placeholder (BOOL, false); `placeholder` қабаты `text/secondary` (Disabled-та `text/disabled`). NavBar іздеу өрісі мен экрандардағы бос өрістер placeholder күйіне ауыстырылды.
- **VideoPlayer:** басқару иконкалары `control/m` басу аймағына оралды (mobile 44, desktop 40); жолақ padding-і `space/4`, биіктігі сол күйі.
- **`size/bubble-max`** Size коллекциясынан Platform коллекциясына көшті: Mobile 280, Desktop 480. Key өзгерді: `ce75c81444ad9eb584691b78fd854b8c520c78cc`.
- Key screens: «Менің оқуым» гитара курсы 2 / 12 (15%) көрсетеді; экрандар орналасуы ретке келтірілді; prototype байланыстары толықтырылды (TabBar, NavBar, артқа, карточкалар).

## 0.9.0
- Жаңа компонент **MessageBubble** (26-шы): Direction=Incoming|Outgoing, Text, Time; көпіршік HUG + `maxWidth` = `size/bubble-max`, «құйрық» бұрышы radius/8; жеке беті және Docs.
- Жаңа токен `size/bubble-max` = 280 (Size, WIDTH_HEIGHT, `var(--size-bubble-max)`).
- Key screens: жаңа «Chat dialog» (mobile, desktop); Chats тізімінен Мади Серік диалогына өту; чат тізімдеріндегі аватар әріптері түзетілді.
- SKILL.md: «Чат диалогы» құрылым үлгісі; «жоқ» тізімінен чат диалогы алынды.

## 0.8.0
- Жаңа иконкалар **Actions / Volume**, **Actions / Fullscreen** (28-29): outline 1.5, дөңгелек ұштар, 24×24, `icon/color`.
- VideoPlayer: басқару жолағына Volume және Fullscreen қосылды (үш вариантта).
- Ескерту: вектор жолын `vectorPaths` арқылы ауыстырғанда `strokeCap` NONE-ге түседі — ROUND-ты қайта қой.

## 0.7.0
- Жаңа иконка **Learning / Pause** (27-ші): Play-мен бір стиль, outline 1.5, 24×24, `icon/color`.
- VideoPlayer: жаңа `State=Playing` (ортада батырма жоқ, басқаруда Pause); Paused ↔ Playing ауысуы компонент ішінде.

## 0.6.1
- VideoPlayer: экран фоны `surface/accent-subtle` → `surface/sunken`. Dark-та Play батырмасының фонмен контрасты 1,92:1 → 2,7:1 (Light 5,19:1); ақ Play белгісі мен батырма 5,7:1.

## 0.6.0
- Жаңа компонент **VideoPlayer** (25-ші): State=Paused|Loading, экран 16:9 бекітілген (`surface/accent-subtle`), Play батырмасы `accent/default` + `size/avatar-m`, басқару жолағы: Play иконкасы, Time (Caption), ішкі ProgressBar; жеке беті және Docs. Playing күйі жоқ: Pause иконкасы жоқ.
- Key screens: жаңа «Lesson» экраны (mobile, desktop): VideoPlayer, сабақ жоспары, курс мазмұны (desktop), бекітілген «Сабақты аяқтау».

## 0.5.1
- ProgressBar: трек `surface/sunken` → `border/default` (21 вариант, Docs). Ақ карточкада 0% жолақ көрінбей қалатын.
- Key screens: жаңа «Course detail · purchased» экраны (mobile, desktop): прогресс, Сабақтар тізімі, «1-сабақты бастау»; Менің оқуым тізімі соған апарады.

## 0.5.0
- Жаңа компонент **ProgressBar** (24-ші): Value=0…100, 5% қадам, трек `surface/sunken`, толтыру `accent/default`, биіктігі `space/8`, `radius/full`; жеке беті және Docs.
- ListItem: жаңа `Show Progress` қасиеті (әдепкі false, бар қолданыстар өзгермейді), ішкі ProgressBar Value-і сыртқа ашық.
- Key screens: жаңа «Менің оқуым» экраны (mobile, desktop), прогресспен; Payment success «Курсты бастау» соған апарады; Каталог ↔ Менің оқуым ауысуы.
- SKILL.md: кітапхана файлының ішінде key-мен импорт жарияланған көшірмені әкелетіні туралы ескерту.

## 0.4.0
- Input: жаңа `State=Success` варианты (M, L). Жиек пен helper `status/success`, Light/Dark екеуінде тексерілді. Күйлер қатары: Default, Hover, Focus, Error, Success, Disabled.
- Key screens: Checkout (mobile, desktop) промокод өрісі Success күйінде. Mobile Checkout бекітілген төменгі панельге көшірілді.

## 0.3.2
- SKILL.md: «Бекітілген төменгі панель» үлгісі (800 вьюпорт, absolute + `numberOfFixedChildren`, токенді `buy-bar-spacer`) және `scrollBehavior` жоқ екені туралы ескерту.
- Key screens: Screen / Course detail осы үлгіге көшірілді; mobile-ға «Пікірлер», desktop-қа «Не үйренесің» қосылды, аватар әріптері түзетілді.

## 0.3.1
- CourseCard: `body` FILL, `meta` FILL (үш вариантта). Әдепкі биіктік өзгермеді (370), бірақ карточка қатарда созылса, баға мен «Сатып алу» түбіне тартылады.
- Key screens: Desktop / Courses карточкалары қатарда бірдей биіктікте. Курс карточкаларындағы Avatar-да автордың өз әріптері тұр («AK» орнына).

## 0.3.0
- Desktop нұсқасы: NavBar, NavLink, `size/content-max`, `size/sidebar`, `size/aside`, `size/form`, `size/narrow` токендері.
- Hover/Pressed анимациясы компоненттерде (Button, Input, ProfileCard, CourseCard, NavLink), `Elevation/*` effect стильдері.
- 23 компонент: ListItem, Switch, ResultState, Spinner, RatingStars, ReviewCard, PageDots, OnboardingSlide, SegmentedControl қосылды.
- Platform: `control/m`, `control/l`, `layout/page-padding`, `layout/card-padding`.
- Icon Context коллекциясы: иконка түсі мода арқылы (Success, Error модалары қосылды).
- Контраст түзетулері: Dark `accent/hover`, `status/error-subtle`, жаңа `border/strong`.
- Тазалау: қолданылмайтын токендер мен 2 иконка өшірілді. Әр компоненттің жеке беті және құжаттамасы бар.

## 0.2.0
- Компоненттер: Button, Input, Avatar, SkillTag, StatusBadge, карточкалар, TabBar, Header, Modal.

## 0.1.0
- Бастапқы қаңқа: ережелер, каталог жобасы.
