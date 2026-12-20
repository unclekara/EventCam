# EventCam

[Русский](#русский) · [English](#english) · [Скачать APK / Download APK](https://github.com/unclekara/EventCam/releases/latest)

## Русский

**EventCam передаёт видео с камеры Android-смартфона прямо в браузер компьютера по локальной сети.** Телефон сам запускает веб-сервер. Откройте его адрес на Windows или macOS, введите код с экрана телефона и смотрите видео по WebRTC. На компьютер ничего устанавливать не нужно.

Во время показа можно сделать снимок, открыть его на телефоне и рассмотреть детали на большом экране. Закройте снимок, чтобы вернуться к живому видео.

### Быстрый старт

1. [Скачайте последнюю версию](https://github.com/unclekara/EventCam/releases/latest) и установите файл `.apk` из раздела **Assets** на телефон с Android 10 или новее.
2. Подключите телефон к Wi-Fi. Компьютер может быть подключён к тому же роутеру по Wi-Fi или кабелю.
3. Откройте EventCam, разрешите доступ к камере и нажмите **Начать трансляцию** вверху слева. Разрешите уведомления, чтобы управлять эфиром при заблокированном экране.
4. Нажмите **IP / QR**. В браузере компьютера откройте адрес с телефона целиком, например `http://192.168.1.25:8080`, и введите шестизначный код.

Чтобы завершить эфир, нажмите **Остановить трансляцию** вверху слева или **Остановить** в уведомлении. Закрытие вкладки оставляет трансляцию активной.

### Управление

| Задача | Как это сделать |
| --- | --- |
| Настроить видео | Нажмите индикатор FPS справа вверху. Выберите разрешение, частоту кадров и поправку экспозиции. Доступны режимы до 1920×1080 и 60 кадров/с в зависимости от устройства. |
| Выстроить кадр | Кнопка ↻ переключает камеры. Сетка видна только на телефоне. |
| Показать фото | Нажмите большую белую кнопку внизу по центру. Откройте **Галерею** слева от неё и выберите снимок. Зритель увидит выбранный JPEG. Миниатюры остаются на телефоне. |
| Рассмотреть детали | В браузере меняйте масштаб колесом мыши или двойным щелчком. Перетаскивайте увеличенное изображение мышью. Клавиша **F** включает и выключает полноэкранный режим. |
| Удалить фото | Удерживайте миниатюру или нажмите **Удалить снимок** под открытым фото. Удаление требует подтверждения. |
| Сменить язык | Откройте **☰ → Язык**. На странице ввода кода в браузере язык выбирается отдельно. |

### Подключение и ограничения

- Один зритель одновременно. Передаётся только видео, без звука и записи. Снимки сохраняются на телефоне в разрешении видеокадра.
- После запуска можно заблокировать экран. Фоновая работа и фактическая частота кадров зависят от телефона и сети.
- Если страница не открывается, проверьте адрес, порт TCP 8080 и изоляцию клиентов на роутере. Для WebRTC нужен обмен UDP между устройствами. После смены IP запустите эфир заново.

> **Используйте доверенную локальную сеть.** Страница входа и обмен параметрами подключения работают по HTTP и WebSocket без TLS. QR-код содержит код доступа. Не публикуйте его и не открывайте порт 8080 в интернет.

## English

**EventCam streams your Android phone’s camera directly to a desktop browser over your local network.** The phone hosts the web page. Open its address on Windows or macOS and enter the code shown on the phone to watch via WebRTC. No desktop software is required.

Take a photo during a stream and open it on the phone to inspect details on a larger screen. Close the photo to return to live video.

### Quick start

1. [Open the latest release](https://github.com/unclekara/EventCam/releases/latest) and install the `.apk` file under **Assets** on a phone running Android 10 or later.
2. Connect the phone to Wi-Fi. The computer can use Wi-Fi or Ethernet on the same router.
3. Open EventCam, allow camera access and tap **Start stream** at the top left. Allow notifications so you can stop the stream while the phone is locked.
4. Tap **IP / QR**. Enter the full address shown on your phone in the desktop browser, for example `http://192.168.1.25:8080`, then enter the six-digit code.

To end the stream, tap **Stop stream** at the top left or **Stop** in the notification. Closing the browser tab leaves the stream running.

### Controls

| Task | How to |
| --- | --- |
| Adjust video | Tap the FPS display at the top right to select resolution, frame rate and exposure compensation. Available modes depend on the device, up to 1920×1080 and 60 fps. |
| Frame a shot | Tap ↻ to switch cameras. The grid appears only on the phone. |
| Show a photo | Tap the large white button at the bottom center. Open **Gallery** to its left and select a photo. The viewer sees the selected JPEG. Thumbnails stay on the phone. |
| Inspect details | Use the mouse wheel or double-click to zoom. Drag to pan. Press **F** to toggle fullscreen. |
| Delete a photo | Long-press a thumbnail or tap **Delete photo** below the open image, then confirm. |
| Switch languages | Open **☰ → Language**. The browser has its own language selector on the code entry page. |

### Connection and limits

- One viewer at a time. Video only, without audio or recording. Photos are saved locally at the video frame resolution.
- You can lock the phone after starting the stream. Background operation and actual frame rate depend on the phone and network.
- If the page fails to load, check the address, TCP port 8080 and router client isolation. WebRTC requires UDP traffic between the devices. Restart the stream if the IP address changes.

> **Use a trusted local network.** The sign-in page and connection signaling use HTTP and WebSocket without TLS. The QR code includes the access code. Keep it private and do not expose port 8080 to the internet.

## Автор / Author

Александр Карабатов (Aleksandr Karabatov) · [hellokarabatov@gmail.com](mailto:hellokarabatov@gmail.com)
