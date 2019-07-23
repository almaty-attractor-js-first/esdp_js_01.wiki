[Ссылка на код](https://www.plantuml.com/plantuml/img/dLHDIyD04BtlhzYZ7ZmqgHSF8bJmOWyAtWHPwYA5j8KalVT3hA0ezAA8Mlm7KGmjse-_CFEFdCtQPDtO81vIXddxPkUzdUbE40e_R3Sy5jP3J_AZwZxVhOipNpGuTY763hp1XAA8mmBc7APuXJsynXiEStZ5le8P4xMmvVCjU8G8kzXJl2qk0buLGIZz57x0FdRmEeKhhRO1mYTC88OPzZJerMKpPAmTo9e895-38OpnLjr-t8GnHF11ttWzk-Vag58oZjyH_ARkmakIK4Xp3Dg8DCz9yPH-UnJ7nLINCHtpZOrjiv7ViiwlMTSK-KGM3kZJbxwhLiXGfUG3--jBroofGxnIpqCEpbAf1LHJxZCTcIhR_q9qCo8T6IZAijM3G_DWcJ4LsJhJNAh1pZYvJ9vLDlrw8Td5hwm7ARcDwLWNCz9PkNiY_x13Mq5n7xj9kJtPbBxmh1SOAVVfp21jOaAJV4vMTgXUX1UKLpl3gR5qpY6sAZh_gfZApTLphOTU43TADbfLJBOtLkzD1J-rQ8Zreik6g7jMjN9XjOp6lsSXOsukdLUk9Ux_mBAjiR1I1ZavQ3b3gu2L33SFh6gkn8pOmhvdN4KMugm2QDCPsv7DK_h7_G80)
@startuml
title UML Diagram сервиса по мытью обуви

actor :Мастер: as Master
actor :Курьер: as Cour
actor :Клиент: as Client

usecase (Взять\nзаказ) as Master_UC1
usecase (Завершить\nзаказ) as Master_UC2
usecase (Просмотреть\nзаказ) as Master_UC3

Master --> Master_UC1
Master --> Master_UC2
Master --> Master_UC3

usecase (Начать\nдоставку) as Cour_UC1
usecase (Выполнить\nдоставку) as Cour_UC2
usecase (Отменить\nдоставку) as Cour_UC3
usecase (считать\nQR) as Cour_UC4

Cour --> Master_UC3
Cour --> Cour_UC1
Cour --> Cour_UC2
Cour --> Cour_UC3
Cour --> Cour_UC4

usecase (Совершить\nзаказ) as Client_UC1

Client --> Client_UC1

usecase (Изменить\nстатус) as General_UC1
usecase (Получить\nинформацию о клиенте) as General_UC2
usecase (Получить\nинформацию о заказе) as General_UC3
usecase (Отправить\уведомление по email) as General_UC4
usecase (Отправить\по email QR) as General_UC5

Client_UC1 --> General_UC5

Master_UC1 --> General_UC1
Master_UC2 --> General_UC1
Cour_UC1 --> General_UC1
Cour_UC2 --> General_UC1
Cour_UC3 --> General_UC1
Client_UC1 --> General_UC1
General_UC1 --> General_UC4

Cour_UC4 --> General_UC2
Cour_UC4 --> General_UC3



@enduml