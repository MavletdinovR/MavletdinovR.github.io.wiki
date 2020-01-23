Тема ВКР: Разработка алгоритмов функционирования интеллектуального агента-контролера в среде цифрового производства

Объект исследований: Разработка алгоритмов функционирования интеллектуального агента-контролера в среде цифрового производства

Предмет исследований: алгоритм функционирования интеллектуального агента-контролера в среде цифрового производства

Процессы верхнего уровня:

А1 Определить контролируемые параметры

А2 Подготовить точку контроля

А3 Собирать данные

А4 Анализировать данные

А5 Обработка ошибок

Роль: Контролер

Цель моделирования: выделение процессов, эффективность которых можно улучшить с помощью внедрения мультиагентной системы

## IDEF0
### A-0
![A-0](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/A0.jpg)
### A0
![A0](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/A-0.jpg)
### A1
![A1](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/A1.jpg)
### A2
![A-2](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/A2.jpg)
### A3
![A3](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/A3.jpg)
### A4
![A4](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/A4.jpg)
### A5
![A5](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/A5.jpg)
**Определение конфигурации технических средств:**  ПК с операционной системой Microsoft Windows 10, сервер Microsoft SQL Server.

**Определение конфигурации программных средств:** двухуровневая.

**Определение допустимых видов хранилищ и их размещения:** БД под управлением MS SQL Server Express, файл формата .xls.

## DFD
### A24
![A24](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/A24.jpg)
### A33
![A33](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/A33.jpg)
### A42
![A42](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/A42.jpg)
### A43
![A43](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/A43.jpg)
### A45
![A45](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/A45.jpg)
### A51
![A51](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/A51.jpg)
### A53
![A53](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/A53.jpg)
* [ER-диаграмма потоков](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/Er%20диаграмма%20потоков.txt)
![](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/er%20diagramma.png)
* [ER-диаграмма ролей](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/er%20ролей.txt)

![](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/er%20ролей.png)
* [ER-диаграмма модулей](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/Er%20модуля.txt)
![](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/Er%20модуля.png)
## Определение числовых показателей для цели потенциального проекта автоматизации
В данной системе представлен модуль для упрощения контролирования процессов в производстве, этой ролью занимается интеллектуальный агент-контролёр. Любой процесс в производстве необходимо отслеживать и контролировать, поэтому на каждом производстве присутствуют минимум один или несколько контролёров, все зависит от масштаба производства, и весь их контроль не обхватывает все производство, поэтому интеллектуальный агент-контролёр будет разгружать часть полномочий с контролёров и делать основные операции контроля на производстве.

В среднем, предположим, контролёр тратит время на проверку продукции около 60 минут, ему необходимо получить готовый экземпляр, проверить его параметры с помощью приборов на стандарт Гост, дать заключение ,можно ли это исправить,подправив процесс, или это брак, выявить причину и разработать метод ее решения. В данном случае агент-контролёр будет экономить время, путем изначального отслеживания продукта до его завершающей стадии (выпуска), проверять параметры процесса и отслеживать по границам контрольных карт ее невыход, если процесс выйдет за рамки он предупредит об этом и процесс можно будет остановить без лишних потерь сырья и времени, это сэкономит многую часть ресурсов производства. Суммарное время, которое будет экономить этот модуль около 30 мин/день и 1000р/день.

Использование подобного решения на производстве позволяет экономить большое количество времени, сократить количество персонала до минимума и уменьшить на него нагрузку, оставив в обязанностях наблюдение за системой, что делает её экономически выгодной.

## Определение числовых показателей для трудозатрат на разработку программных средств

### Определение числа и сложности функциональных точек для модулей и хранилищ
![](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/показатели1.jpg)

### Расчет сложности разработки методом FPA/IFPUG.
![](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/fpa.jpg)

### Расчет трудозатрат на разработку «с нуля» методом COCOMO II.
![](https://github.com/MavletdinovR/MavletdinovR.github.io/blob/master/cocomo2.jpg)

## Вывод
Данная система является экономически выгодной и реализуемой в рамках дипломного проекта.