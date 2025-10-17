```mermaid
graph TB
    %% Центральные понятия
    Person[Человек]
    RailwaySystem[Железнодорожная система]
    
    %% Участники
    Passenger[Пассажир]
    Cashier[Кассир]
    Conductor[Проводник]
    
    %% Инфраструктура
    Station[Вокзал]
    TicketOffice[Касса]
    Platform[Платформа]
    
    %% Транспорт
    Train[Поезд]
    Carriage[Вагон]
    Compartment[Купе]
    Seat[Место]
    
    %% Билеты
    Ticket[Билет]
    ETicket[Электронный билет]
    PaperTicket[Бумажный билет]
    
    %% Маршрут
    Route[Маршрут]
    DepartureStation[Станция отправления]
    ArrivalStation[Станция назначения]
    
    %% Характеристики
    ServiceClass[Класс обслуживания]
    Price[Цена]
    Tariff[Тариф]
    
    %% Процессы
    Booking[Бронирование]
    Payment[Оплата]
    Sale[Продажа]
    
    %% Конкретные экземпляры
    Tatarstan-Premium[Татарстан-Премиум]
    Kazan[Казань-Пассажирская]
    Almetyevsk[Альметьевская]
    GalimovaLR[Галимова Л.Р.]
    NizamovAN[Низамов А.Н.]
    
    %% Связи наследования
    Passenger -->|наследник| Person
    Cashier -->|наследник| Person
    Conductor -->|наследник| Person
    
    ETicket -->|наследник| Ticket
    PaperTicket -->|наследник| Ticket
    
    TicketOffice -->|часть| Station
    Platform -->|часть| Station
    
    Carriage -->|часть| Train
    Compartment -->|часть| Carriage
    Seat -->|часть| Compartment
    
    DepartureStation -->|часть| Route
    ArrivalStation -->|часть| Route
    
    %% Экземпляры
    Tatarstan-Premium -.->|например| Train
    Kazan -.->|например| DepartureStation
    Almetyevsk -.->|например| ArrivalStation
    GalimovaLR -.->|например| Cashier
    NizamovAN -.->|например| Passenger
    
    %% Функциональные связи
    Cashier -->|работает_в| TicketOffice
    Cashier -->|обслуживает| Passenger
    Cashier -->|оформляет| Ticket
    Passenger -->|покупает| Ticket
    Train -->|следует_по| Route
    Conductor -->|обслуживает| Passenger
    
    %% Атрибутивные связи
    Ticket -->|имеет| Price
    Ticket -->|имеет| ServiceClass
    Price -->|определяется| Tariff
    Ticket -->|содержит| Seat
    
    %% Процессные связи
    Passenger -->|осуществляет| Booking
    Booking -->|результат| Ticket
    Passenger -->|осуществляет| Payment
    Payment -->|для| Ticket
    Cashier -->|осуществляет| Sale
    Sale -->|результат| Ticket
    
    style Person fill:#11587d
    style Passenger fill:#a82828
    style Cashier fill:#6c2470
    style Ticket fill:#663915
    style Train fill:#137013
    style Station fill:#70680a
```
