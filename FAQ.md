## How do I add an overlay to my stream? / Как добавить оверлей в стрим?

EN <img src="https://flagcdn.com/20x15/us.png" width="20" height="15" alt="US">
In your streaming program add a **Browser** source and paste the overlay URL from the editor (*Scene* panel → *Copy*). Set the source width and height to the scene size shown in the editor and don't stretch the source — the overlay scales itself and stays sharp.
- `http://127.0.0.1:4777/overlay` — shows the **active** scene: switch scenes in the editor (*Activate*) or from the tray menu, nothing to change in the streaming program.
- `http://127.0.0.1:4777/overlay?id=<scene>` — always shows one scene.

RU <img src="https://flagcdn.com/20x15/ru.png" width="20" height="15" alt="RU">
В программе для стрима добавьте источник **«Браузер»** и вставьте адрес оверлея из редактора (панель «Сцена» → «Копировать»). Ширину и высоту источника задайте как размер сцены в редакторе и не растягивайте источник — оверлей масштабируется сам и остаётся чётким.
- `http://127.0.0.1:4777/overlay` — показывает **активную** сцену: переключайте сцены в редакторе («Активировать») или в меню трея, в программе для стрима ничего менять не нужно.
- `http://127.0.0.1:4777/overlay?id=<сцена>` — всегда показывает одну сцену.

## Which Browser source settings should I use? / Какие настройки источника «Браузер» включить?

EN <img src="https://flagcdn.com/20x15/us.png" width="20" height="15" alt="US">
In the Browser source properties turn on the option that shuts the source down when it is not visible (it is called **“Shutdown source when not visible”** or similar).
- An overlay in a scene that is not shown stops working completely: no animations, no CPU load.
- For **live subtitles**: speech is recognized only while subtitles are **on air** (or during a test from the settings) — a preview in a browser doesn't start the engines. With this option an overlay outside the live scene is not even loaded, so nothing is recognized or sent anywhere.
- After the source becomes visible again the overlay reloads in a second and picks up the current state (scene, counters, track).

RU <img src="https://flagcdn.com/20x15/ru.png" width="20" height="15" alt="RU">
Включите в свойствах источника «Браузер» галочку, которая отключает источник, когда он не виден (называется **«Отключить источник, когда он не виден»** или похоже).
- Оверлей в сцене, которая сейчас не показывается, полностью перестаёт работать: никаких анимаций и нагрузки на процессор.
- Для **живых субтитров**: речь распознаётся, только пока субтитры **в эфире** (или во время теста из настроек) — предпросмотр в браузере движки не запускает. С этой галочкой оверлей вне эфирной сцены даже не загружается, и ничего не распознаётся и никуда не отправляется.
- Когда источник снова становится видимым, оверлей за секунду загружается заново и берёт текущее состояние (сцену, счётчики, трек).

## Overlays stutter while I play / Оверлеи тормозят, пока я играю

EN <img src="https://flagcdn.com/20x15/us.png" width="20" height="15" alt="US">
If overlays (animations, keys, subtitles) stutter or skip while a full-screen game is in focus, and run smoothly as soon as you switch to another window, the game is taking the graphics card and the streaming program gets what is left. KrogosLab itself still sends data on time — the overlays are drawn by the streaming program's Browser source. Check, from the most effective:
1. **Run the streaming program as administrator** (right-click → *Run as administrator*, or shortcut *Properties → Compatibility → Run this program as an administrator*). Only then can it raise its own priority on the graphics card — many games run with high priority.
2. **Canvas = stream resolution.** If you stream in 1920×1080 and don't record in 4K, set the base (canvas) resolution to **1920×1080** too. A 4K canvas makes the program compose every frame at 4 times the size.
3. **Browser source = scene size.** Make KrogosLab scenes the size of your canvas (1920×1080) and give the Browser source the same width and height. Don't use a 4K Browser source on a 1080p stream.
4. **Browser source frame rate 30** — turn on *Use custom frame rate* in its properties. Overlays don't need 60 frames, and it halves the work.
5. **One encoder for several platforms.** When streaming to two platforms, let the second one use the same encoder as the main stream (“shared encoder” in the multi-stream plugin) — otherwise the video is encoded twice.
6. **Process priority** of the streaming program: *Above normal* or *High* (advanced settings).
7. **Limit the game's frame rate** (60 or your monitor's refresh rate) so the graphics card isn't at 100%.
8. **Light overlays** in KrogosLab (*Settings → General → Overlays*): the scan and wave effects stop and blur inside SVG backgrounds is off; the rest of the animation stays. Turn it on for heavy games.
9. **Turn on “Shutdown source when not visible”** (see above) — overlays of hidden scenes don't load the PC at all.
10. **Streaming over Wi-Fi to two platforms** can drop frames because of the connection — use a cable if you can.

Live subtitles: on a busy PC choose a lighter engine (see *My PC is weak*); the speaker card in *Settings → Subtitles* shows when phrases are waiting in the queue.

RU <img src="https://flagcdn.com/20x15/ru.png" width="20" height="15" alt="RU">
Если оверлеи (анимация, клавиши, субтитры) подтормаживают или пропускают кадры, пока в фокусе полноэкранная игра, и работают ровно, стоит переключиться на другое окно, — игра забирает видеокарту, а программе для стрима достаётся остаток. KrogosLab при этом присылает данные вовремя — оверлеи рисует источник «Браузер» программы для стрима. Проверьте, начиная с самого действенного:
1. **Запускайте программу для стрима от имени администратора** (правый клик → «Запуск от имени администратора» или в свойствах ярлыка «Совместимость» → «Запускать эту программу от имени администратора»). Только так она может поднять себе приоритет на видеокарте — многие игры работают с высоким приоритетом.
2. **Рабочее поле = разрешение стрима.** Если стримите в 1920×1080 и не пишете видео в 4K, поставьте базовое разрешение (рабочее поле) тоже **1920×1080**. При поле 4K программа собирает каждый кадр вчетверо большего размера.
3. **Источник «Браузер» = размер сцены.** Делайте сцены KrogosLab размером с рабочее поле (1920×1080) и ставьте источнику «Браузер» те же ширину и высоту. Источник 4K на стриме 1080p не нужен.
4. **Частота кадров источника «Браузер» — 30**: в его свойствах включите «Использовать пользовательскую частоту кадров». Оверлеям не нужны 60 кадров, а работы вдвое меньше.
5. **Один кодировщик на несколько площадок.** При стриме на две площадки пусть вторая использует тот же кодировщик, что и основной стрим («общий кодировщик» в плагине мультистрима), — иначе видео кодируется дважды.
6. **Приоритет процесса** программы для стрима — «Выше среднего» или «Высокий» (расширенные настройки).
7. **Ограничьте частоту кадров в игре** (60 или частота монитора), чтобы видеокарта не была загружена на 100%.
8. **Лёгкие оверлеи** в KrogosLab («Настройки → Общие → Оверлеи»): эффекты «скан» и «волна» останавливаются, размытие внутри SVG-фонов выключается, остальная анимация остаётся. Включайте для тяжёлых игр.
9. **Включите «Отключить источник, когда он не виден»** (см. выше) — оверлеи скрытых сцен вообще не нагружают компьютер.
10. **Стрим по Wi-Fi сразу на две площадки** может терять кадры из-за связи — по возможности подключитесь кабелем.

Живые субтитры: на загруженном компьютере выберите движок полегче (см. «Слабый ПК»); в карточке говорящего в «Настройки → Субтитры» видно, если фразы ждут в очереди.

## I changed a scene, but the stream shows the old one / Я изменил сцену, а на стриме старая

EN <img src="https://flagcdn.com/20x15/us.png" width="20" height="15" alt="US">
Press *Save* in the editor — open overlays reload the saved scene by themselves. The editor's *Open overlay* button shows the scene with unsaved changes; the stream always shows the saved version.

RU <img src="https://flagcdn.com/20x15/ru.png" width="20" height="15" alt="RU">
Нажмите «Сохранить» в редакторе — открытые оверлеи сами перечитают сохранённую сцену. Кнопка «Открыть оверлей» в редакторе показывает сцену с несохранёнными правками, а стрим — всегда сохранённую версию.

## Live subtitles don't react / Субтитры не реагируют

EN <img src="https://flagcdn.com/20x15/us.png" width="20" height="15" alt="US">
Open *Settings → Subtitles* and check, top to bottom:
1. **“Turn on live subtitles”** is checked and saved.
2. The status bar at the top: subtitles work only while they are **on air**, or after **“Test: start”**.
3. At least one **engine** is turned on and marked *ready*: the cloud needs a Groq key, local engines need a downloaded model.
4. The **level bar** of a source moves when you speak. If you see “Windows or an antivirus did not allow audio recording” — allow KrogosLab access to audio in your antivirus (e.g. Kaspersky: *Host Intrusion Prevention → Manage applications*) and press *Save*.

RU <img src="https://flagcdn.com/20x15/ru.png" width="20" height="15" alt="RU">
Откройте «Настройки → Субтитры» и проверьте сверху вниз:
1. Включено **«Включить живые субтитры»**, и настройки сохранены.
2. Строка состояния вверху: субтитры работают, только пока они **в эфире** или после **«Тест: старт»**.
3. Хотя бы один **движок** включён и отмечен «готов»: облаку нужен ключ Groq, локальным — скачанная модель.
4. **Полоска уровня** у источника двигается, когда вы говорите. Если написано «Windows или антивирус не разрешили запись звука» — разрешите KrogosLab доступ к аудио в антивирусе (например, Kaspersky: «Предотвращение вторжений → Управление приложениями») и нажмите «Сохранить».

## Subtitles appear late when someone talks for a long time / Субтитры запаздывают на длинной речи

EN <img src="https://flagcdn.com/20x15/us.png" width="20" height="15" alt="US">
Turn on **“Live line”** in *Settings → Subtitles*: the text is typed while the person speaks and becomes final when the phrase ends. It works with **Local light — Vosk**, and with **Local Whisper** on the graphics card — put one of them first. The cloud engine always writes whole phrases. Translation while typing needs the local Opus-MT model. The look of the line being typed is set in the widget properties; *Simulate phrases* shows it in the editor.

RU <img src="https://flagcdn.com/20x15/ru.png" width="20" height="15" alt="RU">
Включите **«Строка на лету»** в «Настройки → Субтитры»: текст набирается, пока человек говорит, и становится окончательным, когда фраза заканчивается. Работает с **«Локальный лёгкий — Vosk»** и с **локальным Whisper** на видеокарте — поставьте один из них первым. Облачный движок всегда пишет фразы целиком. Перевод во время набора — через локальную модель Opus-MT. Вид набираемой строки настраивается в свойствах виджета; кнопка «Имитировать фразы» показывает его в редакторе.

## My PC is weak — which subtitle engine should I choose? / Слабый ПК — какой движок субтитров выбрать?

EN <img src="https://flagcdn.com/20x15/us.png" width="20" height="15" alt="US">
Put **Cloud — Groq** first: almost no load on the PC. Add **Local light — Vosk** second as a fallback for when the free limit runs out or there is no internet. Local Whisper gives better quality but loads the CPU — on a weak PC use the *tiny* or *base* model.

RU <img src="https://flagcdn.com/20x15/ru.png" width="20" height="15" alt="RU">
Поставьте первым **«Облако — Groq»**: почти без нагрузки на ПК. Вторым добавьте **«Локальный лёгкий — Vosk»** — на случай, если бесплатный лимит закончится или пропадёт интернет. Локальный Whisper даёт качество лучше, но нагружает процессор — на слабом ПК берите модель *tiny* или *base*.

## Windows SmartScreen warns about the installer / SmartScreen предупреждает об установщике

EN <img src="https://flagcdn.com/20x15/us.png" width="20" height="15" alt="US">
KrogosLab is not signed with a paid certificate yet, so Windows doesn't know the publisher. Click *More info → Run anyway*. You can check the download against `KrogosLab-<version>-SHA256.txt` in the release.

RU <img src="https://flagcdn.com/20x15/ru.png" width="20" height="15" alt="RU">
KrogosLab пока не подписан платным сертификатом, поэтому Windows не знает издателя. Нажмите «Подробнее → Выполнить в любом случае». Загрузку можно сверить с `KrogosLab-<версия>-SHA256.txt` в релизе.

## Do I need a YouTube API key? / Нужен ли ключ YouTube API?

EN <img src="https://flagcdn.com/20x15/us.png" width="20" height="15" alt="US">
No. In *Settings → General* enter just your channel — `@handle`, a channel link or a `UC…` id. Subscribers and viewers are read from the public YouTube pages, and the current live stream is found automatically, so there is nothing to change for each stream.
An API key (YouTube Data API v3, free) is optional: with it the official API is used, which keeps working even if YouTube changes its pages.

RU <img src="https://flagcdn.com/20x15/ru.png" width="20" height="15" alt="RU">
Нет. В «Настройки → Общие» укажите только канал — `@handle`, ссылку на канал или id вида `UC…`. Подписчики и зрители берутся с публичных страниц YouTube, а текущая трансляция находится сама — для каждого эфира ничего менять не нужно.
Ключ API (YouTube Data API v3, бесплатный) — по желанию: с ним используется официальный API, который продолжит работать, даже если YouTube изменит свои страницы.

## How do I apply a theme (Crimson)? / Как применить тему (Crimson)?

EN <img src="https://flagcdn.com/20x15/us.png" width="20" height="15" alt="US">
A theme is a set of backgrounds and ready-made templates. After installing it (*Settings → Modules*), its templates appear in the widget panel on the left under the theme name, e.g. **🎨 Crimson — dark fantasy**.
- Drag a template onto the canvas — like any other widget.
- Or press **“+ Scene in this theme”** — a new scene with all the theme's templates is created; arrange them and press *Save*.

RU <img src="https://flagcdn.com/20x15/ru.png" width="20" height="15" alt="RU">
Тема — это набор фонов и готовых шаблонов. После установки («Настройки → Модули») её шаблоны появляются на панели виджетов слева под названием темы, например **🎨 Crimson — dark fantasy**.
- Перетащите шаблон на холст — как любой другой виджет.
- Или нажмите **«+ Сцена в этой теме»** — создастся новая сцена со всеми шаблонами темы; расставьте их и нажмите «Сохранить».

## How do I edit a widget's SVG background? / Как поправить SVG-фон виджета?

EN <img src="https://flagcdn.com/20x15/us.png" width="20" height="15" alt="US">
Every SVG background is a regular file in `%APPDATA%\KrogosLab\backgrounds`. In the widget properties, under *SVG*, you see its file name and the **Show file** button. Open the file in any SVG editor and save it — the editor and the overlays on stream pick up the change by themselves within a couple of seconds.
- Several widgets and scenes can use the same file — a change applies to all of them.
- If the file was changed outside while the same background was also changed in the editor, nothing is lost: the editor's version is saved as a new file (`name-2.svg`).

RU <img src="https://flagcdn.com/20x15/ru.png" width="20" height="15" alt="RU">
Каждый SVG-фон — обычный файл в `%APPDATA%\KrogosLab\backgrounds`. В свойствах виджета в разделе «SVG» видно имя файла и кнопку **«Показать файл»**. Откройте файл в любом редакторе SVG и сохраните — редактор и оверлеи на стриме подхватят изменения сами за пару секунд.
- Один файл может использоваться в нескольких виджетах и сценах — правка применится везде.
- Если файл поправили снаружи, а этот же фон изменили и в редакторе, ничего не потеряется: версия редактора сохранится новым файлом (`имя-2.svg`).

## Where are my scenes and settings? / Где хранятся сцены и настройки?

EN <img src="https://flagcdn.com/20x15/us.png" width="20" height="15" alt="US">
In `%APPDATA%\KrogosLab`: scenes in `scenes\`, SVG backgrounds in `backgrounds\`, settings in `settings.json`, modules installed from the program in `modules\`, subtitle models in `models\`. Updating or reinstalling KrogosLab keeps this folder; the uninstaller asks before deleting it.

RU <img src="https://flagcdn.com/20x15/ru.png" width="20" height="15" alt="RU">
В `%APPDATA%\KrogosLab`: сцены — в `scenes\`, SVG-фоны — в `backgrounds\`, настройки — в `settings.json`, модули, установленные из программы, — в `modules\`, модели для субтитров — в `models\`. Обновление и переустановка KrogosLab эту папку не трогают; деинсталлятор спрашивает, прежде чем её удалить.
