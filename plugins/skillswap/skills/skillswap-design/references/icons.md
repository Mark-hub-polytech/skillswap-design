# Иконкалар

Иконкалар жеке пак емес: сол файлдағы **Icons** бетінде (fileKey `wovPgJOJ5aBCrXk2lVTO3q`). Барлығы 32 дана, әрқайсысы бөлек COMPONENT.

## Атау форматы

`Категория / Аты`: Arrows, Actions, Social, Learning, Nav, Form. Бір стиль: outline, штрих 1.5, торы 24×24, штрихты (stroke) векторлар.

## Қою және түсі

```js
const icon = await figma.importComponentByKeyAsync(KEY);
const inst = icon.createInstance();
inst.resize(20, 20); // иконка өлшемі: 16 (тег, мета), 20 (батырма, тізім), 24 (Tab, Header), 40–80 (нәтиже, иллюстрация)
```

Түсті **қолмен берме**. Иконка түсті `icon/color` айнымалысынан алады, ал ата-ана фреймге Icon Context модасы қойылады. Мода аттары: Primary, Secondary, Disabled, Accent, OnAccent, Highlight, Success, Error (қара tokens.md).

```js
const ctx = (await figma.variables.getLocalVariableCollectionsAsync()).find(c => c.name === "Icon Context");
parentFrame.setExplicitVariableModeForCollection(ctx, ctx.modes.find(m => m.name === "Accent").modeId);
```

Компоненттер (Button, Input, ListItem, TabItem…) өз модасын ішінде қояды, оларда иконканы ауыстыру (Icon Left, Icon, Action Icon қасиеті) түсті бұзбайды.

## Тізім

| Аты | Key |
|---|---|
| Arrows / Chevron Right | `db5eab22f4875890ffdce99dec54dac66053a245` |
| Arrows / Chevron Left | `a2d8e4b2c948a33f853b8093a7d99a143ace647f` |
| Arrows / Arrow Left | `48c7584144e9d27490d4ea9916799cb97adb4524` |
| Arrows / Swap | `1c8f7f94fc4096193849fc78303bb54f9fe444f6` |
| Actions / Close | `5d40e57a93f46dc88692a7aaceb1136abced7e65` |
| Actions / Plus | `f8ac37248f248d72555bb34eb9fee363e828870c` |
| Actions / Minus | `754e8482a899fadb5ea02b5ac6430ade9bb2eec9` |
| Actions / Alert | `ee0a9f12eab359625b4ad8f5e500ebdbb35a7b3a` |
| Actions / Check | `c81f08635151e0c339f2bc647fa14b4c9cb62cee` |
| Actions / Search | `74322b10126a8f836b7eb1801d59f9313b760520` |
| Actions / Filter | `4fff68d4de3c721964ad3e619710122139d4dc32` |
| Actions / Edit | `5c088abe3e37f6a45753450a77a92e2ca8f31513` |
| Actions / Send | `0651a41d3b11744e641db054cd88168670953cd4` |
| Actions / More | `db24744abca72b9942da6ba833da02670966ce0d` |
| Actions / Volume | `305b21ed354f2066f93cd5a00302fe16323f409c` |
| Actions / Fullscreen | `54febb9cbcc1d91ca6592a17a9c48f8759f25d02` |
| Social / User | `7ca658866224de5f975459313e9b80dc9d532493` |
| Social / Users | `b37cc719d5fb06669d1b506e459c84d8f5326901` |
| Social / Message | `d3312d1bc673babc2ee0648b5da032d5b623bc53` |
| Social / Star | `fd41a70f3d82ba2513528461081960d7ceb07a14` |
| Social / Bell | `b8a0b453df284d0725dd6f675d2c92de48cca720` |
| Learning / Book | `c624e550be908a7e1aa1ed838ad037ae46abe4cf` |
| Learning / Play | `7de2f77328e8842db4e4455096fdf616a260b79e` |
| Learning / Pause | `6aaf4ffdde5ac91fc498659a593088d5c2df6af2` |
| Learning / Clock | `bd3c7c1db2d20f07af3883a1ea288ebabbd8945f` |
| Learning / Calendar | `8e16f54573ef0868a9fd9547319aa03b3084b2b4` |
| Learning / Music | `1cf6dfea30fb37d79516d0d1df8303132f1b5e8a` |
| Learning / Language | `9921469d775853432708e06a7d90473047d7beb1` |
| Nav / Home | `4d4bd7481da0f30ff5626ef64f83ea91e8a10ac4` |
| Nav / Shop | `6d8a20d843f893ae98804c83362d7c7c3861e71f` |
| Form / Mail | `305a2a5b2421c1cdb6e4a57de0229600e425a516` |
| Form / Lock | `445f261a8acf59aa2352a52f41803bbc151c0115` |

## Жоқ иконкалар

Settings, Heart, Eye, Trash, Download, Share. Қажет болса, ең жақынын ұсын (мысалы, Settings орнына Actions / More не Actions / Edit) және жетпейтінін айт.
