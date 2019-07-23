[Ссылка на код](https://www.planttext.com/)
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