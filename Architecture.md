# Архитектура (HLD)

<img width="1223" height="689" alt="RLDDQnDH5DtFhxZEAWL35zsvaBROQY25Q1Bezfayj9ZCbEGL4H7Q-64bbOeRYnP2GVSnT6oqJlmBz_qZpxqpJWpj9lC-pZdlt7DlLllEzDnUjnFSS8zjrz9kn-n4WMcvk4SXZtZ6b_w8B_2TyDWFE95zIAPFpRxj5S0FVCw_USefJ_s17_Xz1S_ylaBNsbs81b7Sji2UGkmxi2ASOfqG_m" src="https://github.com/user-attachments/assets/4188ae31-89ee-4a0f-afe5-fd6ee165c87c" />

**Ссылка на исходный код:** [docs/hld.puml](https://github.com/Kondrat-Sys/project/blob/main/docs/hld.puml)

## Описание компонентов
* **UI/UX** — интерфейс мобильного приложения (загрузка, экран результатов).
* **API Gateway** — единая точка входа, маршрутизация запросов.
* **ML-Сервис** — изолированный микросервис, содержащий нейросетевую модель детекции.
* **PostgreSQL** — реляционная БД для пользователей и истории.
* **S3-Хранилище** — объектное хранилище для временного хранения загруженных фото/видео.
* **Внешний EXIF-сервис** — библиотека/сервис для чтения метаданных файла.