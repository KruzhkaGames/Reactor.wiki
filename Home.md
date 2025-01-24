![Квадрат - объектив 05 01 2025 21_50_28](https://github.com/user-attachments/assets/55de2a49-67bf-4a9e-b735-3f3a52eef9da)

# Reactor (Alpha)
Добро пожаловать на официальную документацию игрового движка с поддержкой физики и 3D-графики на Python - Реактора!  
**Реактор** разработан компанией **Kruzhka Games**, и наша цель - создать простой и многофункциональный 3D-физический движок для создания компьютерных игр на Python.  
Это - главная страница документации Реактора. Здесь мы разберёмся в основах и создадим небольшую игру.

## Начнём с основ
Создадим небольшое приложение на Реакторе. Для начала, импортируем его в наш код:  
`import Reactor, pygame`  
Реактор предназначен для совместной работы с библиотекой PyGame, поэтому эту библиотеку тоже нужно импортировать.

Далее, создадим объект класса Reactor - он будет отвечать за выполнение абсолютно всех манипуляций.  
`reactor = Reactor.Reactor((1000, 500), 'Test', -100) # размеры окна, заголовок, гравитация по Y`  
Зададим цвет заднего фона с помощью `reactor.set_bgcolor((0, 255, 255)) # цвет в RGB`  
Создадим список объектов сцены `objects = [] # здесь будут находиться объекты`  
Создадим поверхность функцией **model**: `objects.append(reactor.model('untitled.obj', 10, (0, 0, 0), (1, 0, 0, 0), (10, 1, 10)))`, где укажем путь к файлу, массу, позицию, поворот, размер. Подробнее о моделях будет в полной документации.

Создадим цикл PyGame:

    clock = pygame.time.Clock()
    run = True
    
    while run:
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                run = False
        
        pygame.display.flip()
        clock.tick(60)
    
    reactor.shutdown() # закрытие окна
Теперь у нас появляется чёрное окно, которое можно закрыть. Но как отображать наши объекты?

Во-первых, добавим в начало цикла строчку:

    # ...
    while run:
        reactor.step() # шаг в физической симуляции
        # ...
**reactor.step()** обрабатывает 1/60 секунды в физическом движке. Далее, напишем `reactor.set_camera_target((0, 5, -15), objects[0].pos)` - зададим позицию камеры и позицию, на которую она смотрит. В нашем случае на наш объект. Это мы добавим перед `pygame.display.flip()`

Ну и, наконец, напишем после установки положения камеры `reactor.apply_surface(reactor.render())`, отобразив в окне результат рендера сцены.

### Полный код:

```
import Reactor, pygame

reactor = Reactor.Reactor((1000, 500), 'Test', -100) # размеры окна, заголовок, гравитация по Y
reactor.set_bgcolor((0, 255, 255)) # цвет в RGB

objects = [] # здесь будут находиться объекты
objects.append(reactor.model('untitled.obj', 10, (0, 0, 0), (1, 0, 0, 0), (10, 1, 10))) # импортируем объект и задаём начальную ориентацию

clock = pygame.time.Clock()
run = True

while run:
    reactor.step() # шаг в физической симуляции

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            run = False
    
    reactor.set_camera_target((0, 5, -15), objects[0].pos) # цель камеры
    reactor.apply_surface(reactor.render()) # отрисовка результата рендера
    pygame.display.flip()
    clock.tick(60)

reactor.shutdown() # закрытие окна
```

Всего за 24 строчки кода мы написали игру, где у нас импортируется модель с текстурой. Она просто падает :>  
![Снимок экрана 2025-01-24 094145](https://github.com/user-attachments/assets/2b640728-4571-4b7a-9140-d08fff05ed3c)


## Полная документация
* Гайд на создание моделей
* Класс Reactor - решала <[https://github.com/KruzhkaGames/Reactor/Wiki/Базовый-класс-Reactor](https://github.com/KruzhkaGames/Reactor/wiki/%D0%91%D0%B0%D0%B7%D0%BE%D0%B2%D1%8B%D0%B9-%D0%BA%D0%BB%D0%B0%D1%81%D1%81-Reactor)>
* Подробнее о Реакторе