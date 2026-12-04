# Токендер

Файл: SkillSwap Design System, fileKey `wovPgJOJ5aBCrXk2lVTO3q`. Түс — тек Theme семантикалық айнымалылары; Primitives коллекциясы жариялауда жасырылған (оны қолданба, оның кілті жоқ).

## Қалай байлау керек

```js
const v = await figma.variables.importVariableByKeyAsync(KEY);
// түс: заливке
node.fills = [figma.variables.setBoundVariableForPaint({type:"SOLID",color:{r:0,g:0,b:0}}, "color", v)];
// сан: шегініс, gap, радиус, өлшем
node.setBoundVariable("paddingLeft", v);   // itemSpacing, topLeftRadius…, width, height, minHeight
// мәтін: тек стиль
const s = await figma.importStyleByKeyAsync(STYLE_KEY); await node.setTextStyleIdAsync(s.id);
// мода: түбірлік фреймге. Коллекцияны импортталған айнымалыдан ал
const anyTheme = await figma.variables.importVariableByKeyAsync("e6b9b03610e32e0ea0bc96b56ea60b614521f4f4"); // text/primary
const theme = await figma.variables.getVariableCollectionByIdAsync(anyTheme.variableCollectionId);
frame.setExplicitVariableModeForCollection(theme, theme.modes.find(m => m.name === "Dark").modeId);
// Platform үшін де солай: controlM = import control/m → collection → modes "Mobile" | "Desktop"
```

## Режимдер

| Коллекция | Режимдер | Қолдану |
|---|---|---|
| Theme | Light, Dark | Түстің бәрі. Түбірлік фреймге қойылады. |
| Platform | Mobile, Desktop | Мәтін өлшемі, control биіктігі, page/card padding. Түбірлік фреймге қойылады. |
| Icon Context | Primary, Secondary, Disabled, Accent, OnAccent, Highlight, Success, Error | Иконка түсі. Компоненттер өзі қояды; қолмен қойма (тек өз иконкаңа түс керек болса). |
| Spacing, Radius, Size | Value | Бір режим. |

## Theme (түс)

| Аты | Key | Light | Dark | Рөлі |
|---|---|---|---|---|
| `surface/page` | `89b5f5275485b59cb3d6b872f1b5c3b8bbdfe99b` | gray/50 #FAFAFB | gray/950 #0C0C11 | Экранның негізгі фоны |
| `surface/card` | `2e478c59fde7b2a943310394cc8af3d31e3debba` | gray/0 #FFFFFF | gray/900 #14141B | Карточка, модал, input фоны |
| `surface/sunken` | `a4d0d063cdb77de3bbcd1b8ae248aaafb4b2a05a` | gray/100 #F4F4F6 | gray/800 #24242E | Ішкі блок, сегмент, өшірілген фон |
| `surface/accent-subtle` | `42e713d4035725de15132241256cdb03de74dec7` | violet/50 #F5F3FF | violet/900 #4C1D95 | Акцентті жеңіл фон: баннер |
| `text/primary` | `e6b9b03610e32e0ea0bc96b56ea60b614521f4f4` | gray/900 #14141B | gray/50 #FAFAFB | Негізгі мәтін |
| `text/secondary` | `3410c5ac4239ab1f929a4f4ddc9e6918d7b9131a` | gray/600 #52525F | gray/400 #9E9EAE | Қосымша мәтін, мета |
| `text/disabled` | `ed88288d20ea71890057521815842fc7c3ce0fca` | gray/400 #9E9EAE | gray/600 #52525F | Өшірілген элемент |
| `text/on-accent` | `f162b7faa5d768c3cd9c8e5c85c99e5f37d79ee3` | gray/0 #FFFFFF | gray/0 #FFFFFF | accent/default үстіндегі мәтін |
| `text/accent` | `edb210ebf26d12f34c886d6e7e859b706b0036a4` | violet/700 #6D28D9 | violet/300 #C4B5FD | Акцентті сілтеме, белсенді мәтін |
| `border/default` | `00362c5ca8e12710fc386b5c44ad4ba0998ca2ab` | gray/200 #E7E7EC | gray/700 #3A3A46 | Карточка жиегі, бөлгіш |
| `border/strong` | `17072be12408d3dac0f546e87192d96636c9b5ab` | gray/500 #6E6E80 | gray/500 #6E6E80 | Input жиегі (контраст ≥ 3:1) |
| `border/focus` | `016a3e7a99b36c0596cb90592ad522353d49e9c7` | violet/500 #8B5CF6 | violet/400 #A78BFA | Фокус сақинасы |
| `accent/default` | `e16f2b9658d5e74900260fca4b9beddf7b29e46c` | violet/600 #7C3AED | violet/600 #7C3AED | Primary батырма, белсенді элемент |
| `accent/hover` | `dd167c2241b524011e8b1b53c6130c78e0f15a8d` | violet/700 #6D28D9 | violet/700 #6D28D9 | Primary hover (desktop) |
| `accent/pressed` | `ebf32afb072399bb1f783158dcc47f583916c1d7` | violet/800 #5B21B6 | violet/800 #5B21B6 | Primary pressed |
| `accent/subtle` | `f4e371a13df0be0c4fb86a594d391022cbe2e988` | violet/100 #EDE9FE | violet/800 #5B21B6 | Secondary батырма, тег фоны |
| `accent/subtle-hover` | `af1fd869e034ed5aa03106158ec40df98a9a9284` | violet/200 #DDD6FE | violet/900 #4C1D95 | Secondary hover, Ghost pressed |
| `highlight/default` | `032130221763833d60eb2439bc1dd23c43954b3a` | pink/500 #EC4899 | pink/400 #F472B6 | Екінші акцент: рейтинг, Learn |
| `highlight/subtle` | `30ed963091f6d0c6896a6e0427e851a735141800` | pink/100 #FCE7F3 | pink/900 #831843 | highlight жеңіл фоны |
| `status/success` | `69ff6a47565ae5146b3509fe4368cc8db3287c61` | green/700 #15803D | green/400 #4ADE80 | Сәттілік мәтін, иконка |
| `status/success-subtle` | `be86c549aa604a6700ebddb0a4250806fc426ff6` | green/100 #DCFCE7 | green/900 #14532D | Сәттілік фоны (Accepted) |
| `status/error` | `937908113e76dac3b2576d5951b23d1488cd5bfc` | red/700 #B91C1C | red/400 #F87171 | Қате мәтін, иконка |
| `status/error-subtle` | `5302590979cb64e73b685d5913b175097c045c85` | red/100 #FEE2E2 | red/950 #450A0A | Қате фоны (Declined) |
| `status/warning` | `63e8fbe1f3ce482b088360ab9ddd4eaaa912c239` | amber/700 #B45309 | amber/400 #FBBF24 | Ескерту мәтін, иконка |
| `status/warning-subtle` | `78d7b24a104a5adac3b169acef35c2d56b0952fe` | amber/100 #FEF3C7 | amber/900 #78350F | Ескерту фоны (Pending) |

Контраст тексерілген: мәтін/фон жұптары ≥ 4.5:1, input жиегі ≥ 3:1 екі тақырыпта. `text/disabled` пен `border/default` декоративті, контраст талап етілмейді.

## Spacing

| Аты | Key | px |
|---|---|---|
| `space/4` | `6e549f533b2af03be280d841db4c8688b7e6f2fd` | 4 |
| `space/8` | `32574b847fdcb4af774fabff59bf4d2c058eb52e` | 8 |
| `space/12` | `b6b57a150b6ae50454c11d84ff2c88056d38f8cb` | 12 |
| `space/16` | `fe2cb05556558b22e4b10084ca9ff681e17c607c` | 16 |
| `space/24` | `f87cf628262df375619c025f42b3402e106568d1` | 24 |
| `space/32` | `658dce1af32a12af0112870953ac91ccf30b285e` | 32 |
| `space/48` | `c0255a2aae313f6ef10ac2b5bbb20c0af54949d4` | 48 |

## Radius

| Аты | Key | px | Қайда |
|---|---|---|---|
| `radius/4` | `f59c3f35b09c79a83f4a7983a8fc68832695fba6` | 4 | Кіші элемент: Checkbox қорабы |
| `radius/8` | `0a107e885c5f5f92fd4f21f13516f62dbb02f67b` | 8 | Контрол: батырма, input |
| `radius/16` | `04ec4180c19e3e23634f9a4b43d50022b38bebe7` | 16 | Карточка |
| `radius/24` | `7224a2fd517e12a15cc3ef428f2dee6e829009b1` | 24 | Модал, sheet, иллюстрация |
| `radius/full` | `62236c313b383a31bcd15553898781ac28454daf` | 999 | Аватар, тег, шеңбер |

## Size

| Аты | Key | px | Қайда |
|---|---|---|---|
| `size/touch-min` | `186b03a7cdfe25b6c4f85ea828024de6ed1ee177` | 44 | Мобильді минималды тап-зона |
| `size/avatar-s` | `f89fac8540ca6186f7d1375e6cd2e0d582285953` | 32 | Avatar S |
| `size/avatar-m` | `cf7e85ce7d6f676e067fbc40ba470df52e24149f` | 48 | Avatar M, Spinner |
| `size/avatar-l` | `41876b0b4ee7565c8bfdf546fcd95ff308236037` | 80 | Avatar L, нәтиже иконкасы |
| `size/cover-height` | `c9adc11d5081a5b00a96c017b1c8358be2c4ee29` | 140 | Курс карточкасы мұқабасы |
| `size/illustration` | `1824949676c5c3e3240bcb60037ab9b0a48862a7` | 240 | Онбординг, курс беті иллюстрациясы |
| `size/icon-circle` | `66b68ef0d7f9841a168654d76eec788c231e2e7e` | 40 | ListItem иконка шеңбері |
| `size/switch-w` | `1e0bf5d7d64e0b9f18588d9f00401120c313e42c` | 48 | Switch ені |
| `size/switch-h` | `1afb4f0c6496e9257cb6f4913b158d42a63a49e4` | 28 | Switch биіктігі |
| `size/switch-thumb` | `4ff867d6987e5c1ed85bc73f936607e4d1756bf2` | 20 | Switch бегунок |
| `size/content-max` | `6f85eb6dd5c8998a931190eba6bb2fc2837f0157` | 1200 | Desktop контент ені |
| `size/sidebar` | `252a81ea987d5bcfd31e4cf3867da7b8bd37383f` | 320 | Desktop бүйір панель, іздеу, Segmented |
| `size/aside` | `21d5e4258d8e71285fad8335923db15daff287a6` | 376 | Desktop оң жақ сатып алу/тапсырыс панелі |
| `size/form` | `d3049f6a5a096246e08d893b329e3da378946d85` | 400 | Desktop кіру формасы, диалог |
| `size/narrow` | `5d166d0c92663becdc0120d25725226ffbe14089` | 640 | Desktop тар баған (баптаулар) |
| `size/bubble-max` | `ce75c81444ad9eb584691b78fd854b8c520c78cc` | Mobile 280 · Desktop 480 | MessageBubble көпіршігінің ең үлкен ені (maxWidth). **Platform** коллекциясында |
| `size/textarea-min` | `2a116ddf69253e0d0c8790ee02e8dbc73d0db704` | 96 | Textarea өрісінің ең кіші биіктігі (minHeight, 3 жол) |
| `size/checkbox` | `df3f4b2f087c24c46412256808ed5a866eb432bc` | 20 | Checkbox қорабы, Radio шеңбері |
| `size/radio-dot` | `334bdce430b12217aec0f9106ff593b9aafabb36` | 8 | Radio ішкі нүктесі |

## Platform (Mobile / Desktop)

| Аты | Key | Mobile | Desktop | Қайда |
|---|---|---|---|---|
| `control/m` | `262339011bb665173c599faca31a85e679193918` | 44 | 40 | Әдепкі контрол биіктігі (Button M, Input M) |
| `control/l` | `8139687c9ec9f1fbbae20254c3863397b2b55905` | 52 | 48 | Үлкен контрол (мобильді формалар) |
| `layout/page-padding` | `8bc294afe2f892bf9e52cc409b3acdbb57d31a52` | 16 | 32 | Экран жиек шегінісі |
| `layout/card-padding` | `6b0811a6d2598b031d6916f299c90bd256038d0c` | 16 | 24 | Карточка ішкі шегінісі |
| `type/h1/size` | `ea845b2be6977445ff5249e7e793c58377082377` | 28 | 36 | H1 қаріп |
| `type/h1/line` | `71c843ec553a3bb7772a3a645005f4a9968e6f7a` | 32 | 44 | H1 жол |
| `type/h2/size` | `e0a5255e7a7d0499278f3f30741b5eefa5bffad2` | 22 | 28 | H2 қаріп |
| `type/h2/line` | `abdbaadc75739b73e8abd0683c1de16fbbe4238b` | 28 | 36 | H2 жол |
| `type/h3/size` | `f0aba2b9336411865a8360b7eed04fdb48856817` | 18 | 20 | H3 қаріп |
| `type/h3/line` | `2183e71a530d891d57ace5ea81be076e5c6866e7` | 24 | 28 | H3 жол |
| `type/body-m/size` | `d1a58111d01cc4093f62ba7b941cb52c37aff570` | 16 | 16 | Body/M қаріп |
| `type/body-m/line` | `d8d1196cae66ddcc3128a30804705ff8ba15611a` | 24 | 24 | Body/M жол |
| `type/body-s/size` | `c3d9fcbe8067dcc9f49d76441e0ded2bc9aeb00e` | 14 | 14 | Body/S қаріп |
| `type/body-s/line` | `74aa47a8b5b69dd236b61a4b4ddd90c147d845ab` | 20 | 20 | Body/S жол |
| `type/label-m/size` | `3d83347c78d2151572ba30f866bc726f332f66b1` | 14 | 14 | Label/M қаріп |
| `type/label-m/line` | `dd4248ce0fd07b67f75cf9dc5bcc803c224fbd9f` | 20 | 20 | Label/M жол |
| `type/label-s/size` | `0e29fd921ec2e0ecdcde0599bee417dc05794025` | 12 | 12 | Label/S қаріп |
| `type/label-s/line` | `8e84e053becd5915f9a8b3544f643f5773d89a36` | 16 | 16 | Label/S жол |
| `type/caption/size` | `a5ea069f6591bcfe6e3a37377f65e08b000f4b6f` | 12 | 12 | Caption қаріп |
| `type/caption/line` | `4d876e9fd996ca5b2e7f662842e55c032fc25aea` | 16 | 16 | Caption жол |

## Мәтін стильдері

Қаріп Inter (кирилл және қазақ әріптерін қолдайды). Өлшем мен жол биіктігі Platform айнымалыларына байланған, сондықтан Mobile/Desktop режимімен ауысады.

| Стиль | Key | Қаріп | Қайда |
|---|---|---|---|
| `Heading/H1` | `4bcacc7c58fa6c1913827fe6467da415182fc491` | Inter Bold | Экран тақырыбы |
| `Heading/H2` | `318745a56280c2db02a755f074581ccf97800326` | Inter Bold | Блок тақырыбы |
| `Heading/H3` | `0ba3e9441930d57a517309342176261451d81b55` | Inter Semi Bold | Карточка, модал тақырыбы |
| `Body/M` | `8f7b7205688c7a29e2fee054682259928dbf03ac` | Inter Regular | Негізгі мәтін |
| `Body/S` | `fa963ff30f8f7f8e654a357a38b5e976a5c584ed` | Inter Regular | Қосымша мәтін |
| `Label/M` | `6af169c8c05cec397a55e9834c41fee3ed8ec416` | Inter Semi Bold | Батырма, таб, өріс атауы |
| `Label/S` | `60d86088c60967ca7fff469fef25951cceb181d3` | Inter Semi Bold | Тег, бейдж, бөлім атауы |
| `Caption` | `6050f7509beee2906295034f9d016beaaaf6dc27` | Inter Regular | Мета, жазба |

## Effect стильдері

| Стиль | Key | Қайда |
|---|---|---|
| `Elevation/Card hover` | `d86d999f3de33c3510fda9d4b31e70c9122923f0` | ProfileCard, CourseCard Hover variant |
| `Elevation/Button hover` | `079d3c75fe2aab2c6ab218f6206e89d5e329e26b` | Primary Button Hover variant |

## Icon Context

Айнымалы `icon/color` (key `888ea39bdc664421490c480e021e6877daff920b`). Мода → түс:

| Мода | Theme түсі |
|---|---|
| Primary | `text/primary` |
| Secondary | `text/secondary` |
| Disabled | `text/disabled` |
| Accent | `text/accent` |
| OnAccent | `text/on-accent` |
| Highlight | `highlight/default` |
| Success | `status/success` |
| Error | `status/error` |
