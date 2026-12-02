## 1.2.1

EN <img src="https://flagcdn.com/20x15/us.png" width="20" height="15" alt="US">
- **New version notice**: KrogosLab checks the latest release on GitHub after start and every 6 hours. When a new version is out, the tray icon shows a notice once (click it to open the download page) and the tray menu gets *Update available* at the top; module and theme updates are reported the same way and lead to *Settings → Modules*. *Settings → General → Updates* shows the status, has *Check now* and a switch to turn the automatic check off. Nothing is downloaded or installed by itself.

RU <img src="https://flagcdn.com/20x15/ru.png" width="20" height="15" alt="RU">
- **Уведомление о новой версии**: KrogosLab проверяет последний выпуск на GitHub после запуска и раз в 6 часов. Когда выходит новая версия, значок в трее один раз показывает уведомление (щелчок открывает страницу загрузки), а вверху меню трея появляется «Доступно обновление»; об обновлениях модулей и тем сообщается так же — с переходом в «Настройки → Модули». В «Настройки → Общие → Обновления» видно состояние, есть кнопка «Проверить сейчас» и выключатель автоматической проверки. Сам KrogosLab ничего не скачивает и не устанавливает.

## 1.2.0

EN <img src="https://flagcdn.com/20x15/us.png" width="20" height="15" alt="US">
- **SVG backgrounds are files** in `%APPDATA%\KrogosLab\backgrounds`: edit them in any SVG editor — the editor and the overlays on stream pick up the change by themselves. The widget properties show the file and a *Show file* button. Existing scenes and templates are moved to files automatically (a backup of the scenes is kept in `scenes\backup-before-files`).
- **Themes are easier to use**: the widget panel groups templates — *My templates* (saved by you; hidden when there are none), **🎨 Techno** (included) and **🎨 Crimson** (theme package). **“+ Scene in this theme”** creates a scene with all templates of a theme.
- New template **Coffee break** in Techno and Crimson. Crimson now has every Techno template except the rotation demo, including a new **Countdown timer** (Crimson 1.1.0).
- **Templates are sized for a 1920×1080 scene** (cards 404×115, chat 341×332), and every text in them is at least 20 px on screen: bigger labels, shorter default texts; the countdown timer shows days, hours, minutes and seconds without unit captions. The basic chat widget uses 20 px by default.
- Subtitles: **speakers are set up in Settings → Subtitles**, right under the **“Test: start”** button — each speaker card shows the sound level, what is happening (listening / speech / recognizing) and the recognized phrase with its translation. The widget keeps only its look and which speakers it shows.
- Subtitles are more reliable: a microphone that couldn't be opened (headset off, its mic muted) or stopped is opened again by itself within a few seconds; finished phrases are no longer dropped when recognition falls behind, and they go before the live-line drafts. The speaker card shows how many phrases are waiting.
- **Light overlays** (Settings → General): for heavy full-screen games — the scan and wave effects stop and blur inside SVG backgrounds is off, the rest of the animation stays; open overlays switch at once. Each widget is now drawn on its own graphics layer, so an animation in one widget no longer redraws the others.
- Smoother overlays under load: KrogosLab keeps spare worker threads, so heavy speech recognition doesn't delay keys and subtitles on the way to the overlay.
- New module **Keyboard & mouse**: shows the keys you press (QWERTY layout), mouse buttons, wheel and mouse movement. Choose the keys on a small keyboard in the widget settings; two modes — all chosen keys dimmed with the pressed ones lit, or only the pressed keys. A short tap stays lit long enough to be seen on stream; keys are also checked against Windows key state, so they don't get stuck and still show when a game runs as administrator. Input is read with Windows Raw Input (works in games, no administrator rights); only the chosen keys leave KrogosLab and only while the widget is on screen.
- Security: the overlay data channel now accepts only KrogosLab's own pages — other websites open in your browser can't read it.
- New fonts: **Grenze Gotisch** and **UnifrakturMaguntia** (blackletter) and **Ruslan Display**. Blackletter fonts have no Cyrillic, so Russian letters are drawn with Ruslan Display automatically.
- **Widget list**: when nothing is selected, the scene properties list all widgets — click a name to open its settings without touching the widget on the canvas.
- **Hide / show** a widget (a hidden widget is not shown on stream) and **lock its position** (it can't be moved or resized by accident; in move mode the cursor shows it is locked).
- **YouTube without an API key**: enter just your channel (@handle or a link) — subscribers and viewers are read from the public YouTube pages, and the current live stream is found automatically; no video id for every stream. The API key is now optional.
- **Chat: Twitch + YouTube in one feed.** The chat of your current YouTube live stream is read by itself (no API key); a platform icon before the name, Super Chat amounts, moderator / member colors. In the widget: *Messages from* — Twitch + YouTube, Twitch only or YouTube only.

RU <img src="https://flagcdn.com/20x15/ru.png" width="20" height="15" alt="RU">
- **SVG-фоны — файлы** в `%APPDATA%\KrogosLab\backgrounds`: правьте их в любом редакторе SVG — редактор и оверлеи на стриме подхватят изменения сами. В свойствах виджета видно файл и кнопку «Показать файл». Существующие сцены и шаблоны переводятся на файлы автоматически (копия сцен сохраняется в `scenes\backup-before-files`).
- **Темы проще применить**: шаблоны на панели виджетов разбиты на группы — «Мои шаблоны» (сохранённые вами; без них группа не показывается), **🎨 Techno** (входит в поставку) и **🎨 Crimson** (пакет темы). **«+ Сцена в этой теме»** создаёт сцену сразу со всеми шаблонами темы.
- Новый шаблон **«Перерыв на кофе»** в Techno и Crimson. В Crimson теперь есть все шаблоны Techno, кроме демо ротации, включая новый **таймер обратного отсчёта** (Crimson 1.1.0).
- **Шаблоны подогнаны под сцену 1920×1080** (карточки 404×115, чат 341×332), и каждый текст в них на экране не меньше 20 px: подписи крупнее, тексты по умолчанию короче; таймер обратного отсчёта показывает дни, часы, минуты и секунды без подписей единиц. Базовый виджет чата — 20 px по умолчанию.
- Субтитры: **говорящие настраиваются в «Настройки → Субтитры»**, сразу под кнопкой **«Тест: старт»** — в карточке каждого видны уровень звука, что происходит (слушаю / речь / распознаю) и распознанная фраза с переводом. В виджете остались только оформление и выбор, кого показывать.
- Субтитры надёжнее: микрофон, который не открылся (гарнитура выключена, её микрофон выключен) или оборвался, через несколько секунд открывается снова сам; готовые фразы больше не теряются, когда распознавание отстаёт, и идут раньше черновиков строки на лету. В карточке говорящего видно, сколько фраз ждёт в очереди.
- **Лёгкие оверлеи** («Настройки → Общие»): для тяжёлых полноэкранных игр — эффекты «скан» и «волна» останавливаются, размытие внутри SVG-фонов выключается, остальная анимация остаётся; открытые оверлеи переключаются сразу. Каждый виджет теперь рисуется на своём слое видеокарты — анимация одного виджета больше не перерисовывает остальные.
- Оверлеи ровнее под нагрузкой: у KrogosLab есть запас рабочих потоков, и тяжёлое распознавание речи не задерживает клавиши и субтитры по пути в оверлей.
- Новый модуль **«Клавиатура и мышь»**: показывает нажатые клавиши (раскладка QWERTY), кнопки мыши, колесо и движение мыши. Клавиши выбираются на мини-клавиатуре в настройках виджета; два режима — все выбранные клавиши бледно, а нажатые подсвечиваются, или только нажатые. Короткое нажатие держится достаточно, чтобы его было видно на стриме; клавиши сверяются с состоянием клавиатуры в Windows — не залипают и видны, даже если игра запущена от администратора. Ввод читается через Windows Raw Input (работает в играх, без прав администратора); из KrogosLab уходят только выбранные клавиши и только пока виджет на экране.
- Безопасность: канал данных оверлеев принимает только страницы самого KrogosLab — другие сайты, открытые в браузере, не могут его читать.
- Новые шрифты: готические **Grenze Gotisch** и **UnifrakturMaguntia** и **Ruslan Display**. В готических шрифтах нет кириллицы, поэтому русские буквы автоматически рисуются шрифтом Ruslan Display.
- **Список виджетов**: когда ничего не выбрано, в свойствах сцены перечислены все виджеты — щелчок по имени открывает настройки, не задевая виджет на холсте.
- **Скрыть / показать** виджет (скрытый не показывается на стриме) и **закрепить** его (нельзя случайно сдвинуть или растянуть; в режиме перемещения курсор показывает, что виджет закреплён).
- **YouTube без ключа API**: достаточно указать канал (@handle или ссылку) — подписчики и зрители берутся с публичных страниц YouTube, текущая трансляция находится сама; id видео на каждый эфир больше не нужен. Ключ API теперь необязателен.
- **Чат: Twitch + YouTube одной лентой.** Чат текущей трансляции YouTube читается сам (без ключа API); значок площадки перед ником, сумма суперчата, цвета модераторов и спонсоров. В виджете: «Сообщения из» — Twitch + YouTube, только Twitch или только YouTube.

## 1.1.0

EN <img src="https://flagcdn.com/20x15/us.png" width="20" height="15" alt="US">
**Modules and themes**
- The main package is now the editor, all basic widgets and the **Techno** theme. Extras are separate packages: choose them in the installer or install, update and remove them later in *Settings → Modules*.
- New module **Now playing (Spotify)** — track name from the Spotify desktop app, no login or API key. *Hide when no music* option; the template's wave now moves.
- New module **Live subtitles RU ⇄ EN** (v0.1.34):
  - speech recognition and translation, language RU / EN detected per phrase;
  - speakers are set in the widget: name, color, on/off, source (microphone, one application such as a call app or a browser, or all sound of an output device) and language;
  - engines in your order with automatic fallback: **Cloud — Groq** (free key), **Local Whisper** (CPU or graphics card), **Local light — Vosk**; offline translation with Opus-MT;
  - **live line**: the text is typed while the person speaks — handy for long speech;
  - speech is processed only while subtitles are on air or during a test from the settings.
- New theme **Crimson** — dark fantasy backgrounds and templates.

**Editor**
- **Active scene**: `/overlay` without an id shows the active scene; switch it with *Activate* next to the scene list or from the tray.
- **Your own templates**: save any widget to the palette; built-in templates can be hidden and restored.
- *Open overlay* shows the scene with unsaved changes.
- Click selects a widget, a second click lets you move it.
- Rotation: buttons to step through views (first / previous / next / last).
- All test buttons of a widget are in the *Check* section at the bottom of its properties; the subtitles widget has *Simulate phrases*.
- Removed: *Entrance animation* and *Play rotation*.
- Fixed: clicking a widget no longer rebuilds all widgets on the canvas.

**Other**
- License and usage terms, third-party notices and a FAQ.

RU <img src="https://flagcdn.com/20x15/ru.png" width="20" height="15" alt="RU">
**Модули и темы**
- Основной пакет теперь — редактор, все базовые виджеты и тема **Techno**. Остальное — отдельные пакеты: выберите их в установщике или ставьте, обновляйте и удаляйте позже в «Настройки → Модули».
- Новый модуль **«Сейчас играет (Spotify)»** — название трека из приложения Spotify, без входа и ключей. Настройка «Скрыть, когда нет музыки»; волна в шаблоне теперь движется.
- Новый модуль **«Живые субтитры RU ⇄ EN»** (v0.1.34):
  - распознавание и перевод речи, язык RU / EN определяется для каждой фразы;
  - говорящие настраиваются в виджете: имя, цвет, вкл/выкл, источник (микрофон, одно приложение — мессенджер, браузер — или весь звук устройства вывода) и язык;
  - движки в вашем порядке с автоматическим переключением: **«Облако — Groq»** (бесплатный ключ), **локальный Whisper** (процессор или видеокарта), **«Локальный лёгкий — Vosk»**; перевод без интернета через Opus-MT;
  - **строка на лету**: текст набирается, пока человек говорит, — удобно для длинной речи;
  - речь обрабатывается, только пока субтитры в эфире или идёт тест из настроек.
- Новая тема **Crimson** — фоны и шаблоны в стиле тёмного фэнтези.

**Редактор**
- **Активная сцена**: `/overlay` без id показывает активную сцену; переключается кнопкой «Активировать» рядом со списком сцен или из трея.
- **Свои шаблоны**: любой виджет можно сохранить в палитру; встроенные шаблоны можно скрыть и вернуть.
- «Открыть оверлей» показывает сцену с несохранёнными правками.
- Первый клик выделяет виджет, второй — включает перемещение.
- Ротация: кнопки перехода по видам (первый / предыдущий / следующий / последний).
- Все тестовые кнопки виджета — в разделе «Проверка» внизу свойств; у субтитров — «Имитировать фразы».
- Убраны «Анимация появления» и «Проиграть ротацию».
- Исправлено: клик по виджету больше не пересобирает все виджеты на холсте.

**Прочее**
- Лицензия и условия использования, сведения о сторонних компонентах и FAQ.

## 1.0.0

EN <img src="https://flagcdn.com/20x15/us.png" width="20" height="15" alt="US">
First release: visual overlay editor · text, rotating text, counters (Twitch / YouTube, summed or separate) · countdown timer · stopwatch with a global hotkey · chat · your own SVG backgrounds with per-layer effects · view rotation · templates · start with Windows or with your streaming program · English / Russian.

RU <img src="https://flagcdn.com/20x15/ru.png" width="20" height="15" alt="RU">
Первый выпуск: визуальный редактор оверлеев · тексты, сменяющиеся тексты, счётчики (Twitch / YouTube, суммой или по отдельности) · таймер обратного отсчёта · секундомер с глобальной клавишей · чат · свои SVG-фоны с эффектами по слоям · ротация видов · шаблоны · автозапуск с Windows или с программой для стрима · английский / русский.
