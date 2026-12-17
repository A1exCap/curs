# Менеджер книг (Літературний) — Курсова робота (Варіант №5)

iOS-додаток на **Swift / SwiftUI** для пошуку книг через **Google Books API** (`/volumes`), збереження «Списку для читання» офлайн і прив'язки фото-нотаток із камери.

## Функціонал
- Пошук книг за назвою, автором або загальним запитом (`q=`, `intitle:`, `inauthor:`) із пагінацією (`startIndex`, `maxResults`).
- Детальна картка книги з обкладинкою, рейтингом, метаданими та повним описом.
- Локальний «Список для читання» (`FileManager` + `reading_list.json` + кешовані файли обкладинок).
- Фото-нотатки до збережених книг через камеру (`UIImagePickerController` / `UIViewControllerRepresentable`).

## Запуск у Xcode на Mac
```bash
git clone https://github.com/A1exCap/curs.git
cd curs
open Coursework_BookManager.xcodeproj
```
Оберіть симулятор (наприклад, **iPhone 15** або **iPhone 16**) і натисніть **Cmd + R**.
