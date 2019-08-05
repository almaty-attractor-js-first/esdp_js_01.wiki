[Ссылка на сервис](https://www.planttext.com/)  
[Ссылка на полное изображение](https://www.plantuml.com/plantuml/img/dLPDQzj04BthL-onEOGIoRtaK59Io2Kvj91Re8X458EjW2tV7RaqXOIwX49BQHjA_u0YgbhrX_mNPlzHt-xQgzLQSg6NQ3Hlvcbczkqu1_t8xqM3RiU9sb4dOASdn-nvst_TyxkCNr76XvHI3YjXjAI2yMlnncEQKiQee0S-4W6Euvz7bpssJryfaJWozvdVPoT-Fmfw6lx2Htp8RpLyU3amG9fHJXajUAp0JZi88mr_e5yqHy12WiykkktGSGRzuDpl1-mHVQO9O6IZmfZVdeK8Js2Dpa9qKT1ll2jq36nQVekI7KtuwlHmxr-SU5lm6za_0vw0Ay4pgx2u1ij7CIZ4f8hbCMX-IgAPfhr7o0npcU2PYhBnqHaVLoYzROKX8wSblobFgA1f9RtbED9akxjFZMOtVMwDpwlnjSpftz64ZrVDw9dib0gm1lj9ZWCguE_q31hIp4dUYvE46kVu6yFEjgTwpOSW9L20QBuM0UXo-YFyngdoKPKHFIjRJi9ehSxhrdgzMc_B6B0HQZJm3ILUIqKh7HRob4L3qrMLuZ9PSxw3K9T2MnK9DwQQi_wE45lxZOd6f14Y91YlIttnqWp408LbzwbzkWVRusvuDhCgYlmXhz8sYQdzKgFC1sWXiLDWvpHXucQXmIdbk7JOYqABb6BCAPwJrIxHp2xQbROgi_nWdTVTkixKwCL2urVo8qT16FJyZbM_sYGZTGQo0snC_WP53y6NyBVmlvUhoro1cSNe_XUZlGnBFiyIrb9CkBoBybSa4m83uqnrBHQi-Ca9kdwxOz6rjjELUMoblZBroVf4nDpa_4rCxq0BML_mcYG3sinQoxa9QCpmDe6cglSSmxQmrNKJbeMuJG2MZkCS1E45_Ylu2m00)
![Diagramme full](https://www.plantuml.com/plantuml/img/dLPDQzj04BthL-onEOGIoRtaK59Io2Kvj91Re8X458EjW2tV7RaqXOIwX49BQHjA_u0YgbhrX_mNPlzHt-xQgzLQSg6NQ3Hlvcbczkqu1_t8xqM3RiU9sb4dOASdn-nvst_TyxkCNr76XvHI3YjXjAI2yMlnncEQKiQee0S-4W6Euvz7bpssJryfaJWozvdVPoT-Fmfw6lx2Htp8RpLyU3amG9fHJXajUAp0JZi88mr_e5yqHy12WiykkktGSGRzuDpl1-mHVQO9O6IZmfZVdeK8Js2Dpa9qKT1ll2jq36nQVekI7KtuwlHmxr-SU5lm6za_0vw0Ay4pgx2u1ij7CIZ4f8hbCMX-IgAPfhr7o0npcU2PYhBnqHaVLoYzROKX8wSblobFgA1f9RtbED9akxjFZMOtVMwDpwlnjSpftz64ZrVDw9dib0gm1lj9ZWCguE_q31hIp4dUYvE46kVu6yFEjgTwpOSW9L20QBuM0UXo-YFyngdoKPKHFIjRJi9ehSxhrdgzMc_B6B0HQZJm3ILUIqKh7HRob4L3qrMLuZ9PSxw3K9T2MnK9DwQQi_wE45lxZOd6f14Y91YlIttnqWp408LbzwbzkWVRusvuDhCgYlmXhz8sYQdzKgFC1sWXiLDWvpHXucQXmIdbk7JOYqABb6BCAPwJrIxHp2xQbROgi_nWdTVTkixKwCL2urVo8qT16FJyZbM_sYGZTGQo0snC_WP53y6NyBVmlvUhoro1cSNe_XUZlGnBFiyIrb9CkBoBybSa4m83uqnrBHQi-Ca9kdwxOz6rjjELUMoblZBroVf4nDpa_4rCxq0BML_mcYG3sinQoxa9QCpmDe6cglSSmxQmrNKJbeMuJG2MZkCS1E45_Ylu2m00)
Полный код диаграммы:
`@startuml`
`title UML Diagram сервиса по чистке обуви`

`actor :Мастер: as Master`
`actor :Курьер: as Cour`
`actor :Клиент: as Client`
`actor :Админ: as Admin`

`usecase (Изменить\nдату\nрождения\nклиента) as Admin_UC1`
`usecase (Изменить\nданные о заказе) as Admin_UC2`
`usecase (Добавить/\nУдалить\nПользователя) as Admin_UC3`
`usecase (Изменить\nтипы чисток) as Admin_UC4`

`Admin --> Admin_UC1`
`Admin --> Admin_UC2`
`Admin --> Admin_UC3`
`Admin --> Admin_UC4`

`usecase (Взять\nзаказ) as Master_UC1`
`usecase (Завершить\nзаказ) as Master_UC2`
`usecase (Просмотреть\nзаказ) as Master_UC3`
`usecase (Добавить\nкомментарий\nк заказу) as Master_UC4`

`Master --> Master_UC1`
`Master --> Master_UC2`
`Master --> Master_UC3`
`Master --> Master_UC4`
`Admin --> Master_UC3`

`usecase (Начать\nдоставку) as Cour_UC1`
`usecase (Выполнить\nдоставку) as Cour_UC2`
`usecase (Отменить\nдоставку) as Cour_UC3`
`usecase (считать\nQR) as Cour_UC4`

`Cour --> Master_UC3`
`Cour --> Cour_UC1`
`Cour --> Cour_UC2`
`Cour --> Cour_UC3`
`Cour --> Cour_UC4`

`usecase (Совершить\nзаказ) as Client_UC1`
`usecase (Забрать\nзаказ\nиз точки\nсамовывоза) as Client_UC2`

`Client --> Client_UC1`
`Client --> Client_UC2`

`usecase (Изменить\nстатус) as General_UC1`
`usecase (Получить\nинформацию о клиенте) as General_UC2`
`usecase (Получить\nинформацию о заказе) as General_UC3`
`usecase (Отправить\nуведомление по email) as General_UC4`
`usecase (Отправить\nпо email QR) as General_UC5`

`Client_UC1 --> General_UC5`
`Admin_UC2 --> General_UC1`
`Master_UC1 --> General_UC1`
`Master_UC2 --> General_UC1`
`Cour_UC1 --> General_UC1`
`Cour_UC2 --> General_UC1`
`Cour_UC3 --> General_UC1`
`Client_UC1 --> General_UC1`
`General_UC1 --> General_UC4`

`Cour_UC4 --> General_UC2`
`Cour_UC4 --> General_UC3`
`@enduml`