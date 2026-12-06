# Словарь ремонтного жаргона (RU / EN / ZH / HI-Hinglish)

При поиске **не переводи** точные обозначения (`820-01527`, `LA-K091P`, `mic2`, `Prs0`, `BQ24259`, `PP_VDD_MAIN`, `4013`), а переводи слова вокруг них на язык площадки.

## Базовые симптомы и питание
| Русский | English | Китайский (ZH) | Индия (Hinglish / HI) |
|---|---|---|---|
| не включается / кирпич | no power / dead | 不开机 / 砖 | dead solution / dead mobile |
| перезагружается каждые 3 мин | restarts every 3 minutes / panic | 三分钟重启 / 重启报错 | auto restart / panic log fix |
| короткое замыкание (КЗ) | short / shorted rail | 短路 / 大短路 | full short / half short |
| утечка / потребление на ЛБП | leakage / DC power supply current | 漏电 / 大电流 / 定电流 / 触发电流 | DC reading / ampere consumption |
| после воды / залитик | liquid damage / water damaged | 进水 / 腐蚀 | water damage solution |
| после падения / ударник | drop damage | 重摔 / 摔机 | drop dead |
| после чужого ремонта | previous repair / butchered | 二修 / 二修机 | already repaired / double work |
| нет изображения / нет подсветки | no display / no backlight | 不显示 / 无背光 / 黑屏 | display light / backlight ways / graphics ways |
| не заряжается | not charging / fake charging | 不充电 / 假充电 / 充不进电 | charging ways / fake charging |
| нет сети / нет модема | no service / searching / no baseband | 无服务 / 无基带 / 正在搜索 | network solution / baseband unknown |
| нет Wi-Fi / серый Wi-Fi | greyed out Wi-Fi / no Wi-Fi | 灰WIFI / 无WIFI | wifi ic solution |
| ошибка прошивки 4013 / 9 | error 4013 / error 9 | 刷机报错 4013 / 报错9 | error 4013 solution |

## Платы, компоненты и пайка (осторожно с ложными друзьями переводчика!)
| Русский | English | Китайский (ZH) | Пояснение |
|---|---|---|---|
| память NAND (iPhone) | NAND flash | **硬盘** (буквально «жёсткий диск»!) | Обычный переводчик переводит «硬盘» как HDD — в ремонте iPhone это **NAND**! |
| память eMMC / UFS | eMMC / UFS | 字库 | В ремонте Android «字库» = флеш-память |
| модем / бейсбенд | baseband | 基带 | — |
| контроллер питания | PMIC | 电源IC / 电源芯片 | — |
| нижний шлейф зарядки | charging port flex | 尾插排线 | Часто виноват в 3-минутных перезагрузках (`mic2` / `Prs0`) |
| расслоение / спайка сэндвича | sandwich board split / reball | 分层 / 贴合 / 中层 | iPhone X и новее |
| отвал / перекатка CPU | CPU reball / swap | 搬板 / 重植CPU / 虚焊 | «虚焊» = холодная пайка / отвал |
| перемычка / мычка | jumper / wire | 飞线 | — |
| схема / boardview | schematic / boardview / bitmap | 原理图 / 点位图 | — |
| карта падений напряжений (диодный режим) | diode mode values | 阻值图 / 二极管值 / 对地阻值 | — |
| маркировка на корпусе чипа | SMD marking / top marking | 丝印 | Запрос: `丝印 <код> 芯片` |
| дежурное питание (ноутбуки) | 3V/5V always-on (ALW) | 待机电压 / 3V 5V | Для ноутбуков и материнок ПК |
| мульт / EC-контроллер | EC / SIO | EC芯片 / IO芯片 | Ноутбуки |
| нет инициализации / нет картинки (ПК/ноут) | no POST / no display | 不亮机 / 跑码不过 / 无显示 | Ноутбуки и материнки |
| прошить BIOS / дамп | BIOS dump / ME region | BIOS程序 / 刷BIOS / 合成ME | Ноутбуки и материнки |
| типовая поломка / болячка | common fault / known issue | 通病 | Отличное слово для поиска на ChinaFix и Bilibili! |
