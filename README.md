# apartment-rental-photos

Публичное хранилище фотографий квартир для аренды с постоянными ID снимков.

## Распределение по городам

Пользователь подтвердил (30.12.2026), что **все 12 фотографий относятся к Краснодару**. Они перенесены из временной папки `Unsorted/` в `Krasnodar/` и получили постоянные ID `KRD-001` … `KRD-012`. Фотографий Адлера среди переданных вложений нет.

| Раздел | Количество фотографий |
|---|---:|
| Краснодар (`Krasnodar/`) | 12 |
| Адлер (`Adler/`) | 0 |
| Не распределено (`Unsorted/`) | 0 |
| **Всего** | **12** |

## Фотографии (`Krasnodar/`)

Все файлы — исходные JPEG-вложения без перекодирования, изменения разрешения, качества или композиции (960×1280, RGB). Несмотря на исходные имена `*.png`, фактический формат содержимого — JPEG, поэтому в репозитории файлы сохранены с расширением `.jpg`. Содержимое файлов при переносе из `Unsorted/` не изменялось.

| ID | Прежний временный ID | Файл | Оригинальное имя файла | Источник | Размер | Разрешение |
|---|---|---|---|---|---:|---|
| KRD-001 | UNS-001 | [`Krasnodar/KRD-001.jpg`](Krasnodar/KRD-001.jpg) | `pasted-image-2.png` | message 1 (11 attachments) | 165726 байт | 960×1280 |
| KRD-002 | UNS-002 | [`Krasnodar/KRD-002.jpg`](Krasnodar/KRD-002.jpg) | `pasted-image-1.png` | message 1 (11 attachments) | 84760 байт | 960×1280 |
| KRD-003 | UNS-003 | [`Krasnodar/KRD-003.jpg`](Krasnodar/KRD-003.jpg) | `pasted-image-3.png` | message 1 (11 attachments) | 86389 байт | 960×1280 |
| KRD-004 | UNS-004 | [`Krasnodar/KRD-004.jpg`](Krasnodar/KRD-004.jpg) | `pasted-image-4.png` | message 1 (11 attachments) | 148702 байт | 960×1280 |
| KRD-005 | UNS-005 | [`Krasnodar/KRD-005.jpg`](Krasnodar/KRD-005.jpg) | `pasted-image-5.png` | message 1 (11 attachments) | 222953 байт | 960×1280 |
| KRD-006 | UNS-006 | [`Krasnodar/KRD-006.jpg`](Krasnodar/KRD-006.jpg) | `pasted-image-6.png` | message 1 (11 attachments) | 235160 байт | 960×1280 |
| KRD-007 | UNS-007 | [`Krasnodar/KRD-007.jpg`](Krasnodar/KRD-007.jpg) | `pasted-image-7.png` | message 1 (11 attachments) | 148806 байт | 960×1280 |
| KRD-008 | UNS-008 | [`Krasnodar/KRD-008.jpg`](Krasnodar/KRD-008.jpg) | `pasted-image-8.png` | message 1 (11 attachments) | 146736 байт | 960×1280 |
| KRD-009 | UNS-009 | [`Krasnodar/KRD-009.jpg`](Krasnodar/KRD-009.jpg) | `pasted-image-9.png` | message 1 (11 attachments) | 171208 байт | 960×1280 |
| KRD-010 | UNS-010 | [`Krasnodar/KRD-010.jpg`](Krasnodar/KRD-010.jpg) | `pasted-image-10.png` | message 1 (11 attachments) | 157879 байт | 960×1280 |
| KRD-011 | UNS-011 | [`Krasnodar/KRD-011.jpg`](Krasnodar/KRD-011.jpg) | `pasted-image-11.png` | message 1 (11 attachments) | 138305 байт | 960×1280 |
| KRD-012 | UNS-012 | [`Krasnodar/KRD-012.jpg`](Krasnodar/KRD-012.jpg) | `pasted-image-1.png` | message 2 ('и эту') | 212900 байт | 960×1280 |

Примечание: имя `pasted-image-1.png` встречается дважды — это два разных снимка из разных сообщений (ID `KRD-002` и `KRD-012`).

## Метаданные и приватность

- Проверено: в исходных вложениях **нет EXIF/GPS-метаданных** (только служебный JFIF-заголовок JPEG). Удалять было нечего; копии в репозитории байт-в-байт совпадают с оригиналами (SHA-256 совпадает).
- Оригиналы сохранены нетронутыми локально вне репозитория.
- Никакой обработки изображений (фильтры, нейросети, пережатие, изменение размера/цветов) не выполнялось.

## Как открывать изображения

- На GitHub: откройте файл в папке [`Krasnodar/`](Krasnodar/) — GitHub показывает изображение в просмотрщике; кнопка **Download raw file** скачивает оригинал.
- Прямая ссылка на страницу файла: `https://github.com/nichose23/apartment-rental-photos/blob/main/Krasnodar/KRD-001.jpg` (и далее по ID).
- Прямая ссылка на оригинал (raw): `https://raw.githubusercontent.com/nichose23/apartment-rental-photos/main/Krasnodar/KRD-001.jpg`.

## Структура репозитория

```text
apartment-rental-photos/
├── Krasnodar/
│   ├── KRD-001.jpg
│   ├── KRD-002.jpg
│   ├── KRD-003.jpg
│   ├── KRD-004.jpg
│   ├── KRD-005.jpg
│   ├── KRD-006.jpg
│   ├── KRD-007.jpg
│   ├── KRD-008.jpg
│   ├── KRD-009.jpg
│   ├── KRD-010.jpg
│   ├── KRD-011.jpg
│   └── KRD-012.jpg
└── README.md
```

## История изменений

- 30.12.2026 — первичная загрузка 12 фото в `Unsorted/` с временными ID `UNS-001`…`UNS-012`.
- 30.12.2026 — по подтверждению пользователя все фото отнесены к Краснодару, перенесены в `Krasnodar/` с постоянными ID `KRD-001`…`KRD-012` (соответствие прежним ID указано в таблице).
