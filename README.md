## Семён Дмитриев — iOS-разработчик

Swift · SwiftUI · Swift Concurrency · SwiftData · UIKit · Swift Testing · Kotlin / Jetpack Compose

### Atloso — география за несколько минут в день

Приложение для изучения стран мира: столицы и флаги 195 стран, три уровня сложности, интервальное повторение ошибок, серия дней и ежедневные напоминания. 6 языков интерфейса.

[<img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" height="40" alt="Download on the App Store">](https://apps.apple.com/app/id6817457122)

<p>
  <img src="assets/atloso-01-welcome.jpg" width="190" alt="Приветствие">
  <img src="assets/atloso-03-capital-question.jpg" width="190" alt="Вопрос о столице">
  <img src="assets/atloso-07-home.jpg" width="190" alt="Главная">
  <img src="assets/atloso-08-progress.jpg" width="190" alt="Прогресс">
</p>

- **iOS:** Swift 6 со strict concurrency, SwiftUI, Observation, SwiftData, UserNotifications, StoreKit, Swift Testing; iOS 26+.
- **Архитектура:** экран + ViewModel, доменный слой без зависимостей от UI (генерация вопросов, правила освоения, серия, план напоминаний) с покрытием тестами, DI через протоколы.
- **Глобус** на Canvas с вращением жестом и подсветкой выученных стран.
- **Датасет** 195 стран на 6 языках собирается скриптами из Wikidata и Natural Earth.
- **Android-версия** на Kotlin + Jetpack Compose с тем же функционалом — готовится к публикации в RuStore.

Исходный код Atloso — в приватном репозитории, покажу на собеседовании.
