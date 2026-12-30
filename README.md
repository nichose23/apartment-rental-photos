# apartment-rental-photos

Публичное хранилище фотографий квартир для аренды с постоянными ID снимков.

## Важно о распределении по городам

В переданных вложениях не было указано, какие фотографии относятся к Краснодару, а какие — к Адлеру (имена файлов вида `pasted-image-N.png` не содержат города или номера квартиры).
Согласно условию задачи, при неочевидной принадлежности фотографии помещаются во временную папку `Unsorted/`. Поэтому **все 12 фотографий** находятся в `Unsorted/` и не приписаны ни к одному городу или квартире.

| Раздел | Количество фотографий |
|---|---:|
| Краснодар (`Krasnodar/`) | 0 |
| Адлер (`Adler/`) | 0 |
| Не распределено (`Unsorted/`) | 12 |
| **Всего** | **12** |

ID `UNS-001` … `UNS-012` постоянные: после уточнения города фотографии можно переместить в `Krasnodar/` или `Adler/` (при необходимости сохранив прежний ID или выдав новый по схеме `KRD-XXX` / `ADL-XXX`).

## Фотографии (`Unsorted/`)

Все файлы — исходные JPEG-вложения без перекодирования, изменения разрешения, качества или композиции (960×1280, RGB). Несмотря на исходные имена `*.png`, фактический формат содержимого — JPEG, поэтому в репозитории файлы сохранены с расширением `.jpg`.

| ID | Файл | Оригинальное имя файла | Источник | Размер | Разрешение |
|---|---|---|---|---:|---|
| UNS-001 | [`Unsorted/UNS-001.jpg`](Unsorted/UNS-001.jpg) | `pasted-image-2.png` | message 1 (11 attachments) | 165726 байт | 960×1280 |
| UNS-002 | [`Unsorted/UNS-002.jpg`](Unsorted/UNS-002.jpg) | `pasted-image-1.png` | message 1 (11 attachments) | 84760 байт | 960×1280 |
| UNS-003 | [`Unsorted/UNS-003.jpg`](Unsorted/UNS-003.jpg) | `pasted-image-3.png` | message 1 (11 attachments) | 86389 байт | 960×1280 |
| UNS-004 | [`Unsorted/UNS-004.jpg`](Unsorted/UNS-004.jpg) | `pasted-image-4.png` | message 1 (11 attachments) | 148702 байт | 960×1280 |
| UNS-005 | [`Unsorted/UNS-005.jpg`](Unsorted/UNS-005.jpg) | `pasted-image-5.png` | message 1 (11 attachments) | 222953 байт | 960×1280 |
| UNS-006 | [`Unsorted/UNS-006.jpg`](Unsorted/UNS-006.jpg) | `pasted-image-6.png` | message 1 (11 attachments) | 235160 байт | 960×1280 |
| UNS-007 | [`Unsorted/UNS-007.jpg`](Unsorted/UNS-007.jpg) | `pasted-image-7.png` | message 1 (11 attachments) | 148806 байт | 960×1280 |
| UNS-008 | [`Unsorted/UNS-008.jpg`](Unsorted/UNS-008.jpg) | `pasted-image-8.png` | message 1 (11 attachments) | 146736 байт | 960×1280 |
| UNS-009 | [`Unsorted/UNS-009.jpg`](Unsorted/UNS-009.jpg) | `pasted-image-9.png` | message 1 (11 attachments) | 171208 байт | 960×1280 |
| UNS-010 | [`Unsorted/UNS-010.jpg`](Unsorted/UNS-010.jpg) | `pasted-image-10.png` | message 1 (11 attachments) | 157879 байт | 960×1280 |
| UNS-011 | [`Unsorted/UNS-011.jpg`](Unsorted/UNS-011.jpg) | `pasted-image-11.png` | message 1 (11 attachments) | 138305 байт | 960×1280 |
| UNS-012 | [`Unsorted/UNS-012.jpg`](Unsorted/UNS-012.jpg) | `pasted-image-1.png` | message 2 ('и эту') | 212900 байт | 960×1280 |

Примечание: имя `pasted-image-1.png` встречается дважды — это два разных снимка из разных сообщений (ID `UNS-002` и `UNS-012`).

## Метаданные и приватность

- Проверено: в исходных вложениях **нет EXIF/GPS-метаданных** (только служебный JFIF-заголовок JPEG). Удалять было нечего; копии в репозитории байт-в-байт совпадают с оригиналами (SHA-256 совпадает).
- Оригиналы сохранены нетронутыми локально вне репозитория.
- Никакой обработки изображений (фильтры, нейросети, пережатие, изменение размера/цветов) не выполнялось.

## Как открывать изображения

- На GitHub: откройте файл в папке [`Unsorted/`](Unsorted/) — GitHub показывает изображение в просмотрщике; кнопка **Download raw file** скачивает оригинал.
- Прямая ссылка на страницу файла: `https://github.com/nichose23/apartment-rental-photos/blob/main/Unsorted/UNS-001.jpg` (и далее по ID).
- Прямая ссылка на оригинал (raw): `https://raw.githubusercontent.com/nichose23/apartment-rental-photos/main/Unsorted/UNS-001.jpg`.

## Структура репозитория

```text
apartment-rental-photos/
├── Unsorted/
│   ├── UNS-001.jpg
│   ├── UNS-002.jpg
│   ├── UNS-003.jpg
│   ├── UNS-004.jpg
│   ├── UNS-005.jpg
│   ├── UNS-006.jpg
│   ├── UNS-007.jpg
│   ├── UNS-008.jpg
│   ├── UNS-009.jpg
│   ├── UNS-010.jpg
│   ├── UNS-011.jpg
│   └── UNS-012.jpg
└── README.md
```

Папки `Krasnodar/` и `Adler/` будут созданы после подтверждения принадлежности фотографий к городам.
