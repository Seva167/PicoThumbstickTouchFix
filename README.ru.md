[English](https://github.com/Seva167/PicoThumbstickTouchFix/blob/main/README.md) · <ins>Русский</ins>

---

# Фикс сенсора касания на стике для pico 4.

## Что это?
Сенсоры стиков на контроллерах pico часто залипают, думая что на них палец, что приводит к залипанию жестов в таких играх как VRChat.
Мой друг нашел способ достаточно просто это починить используя немного припоя.

## Инструкции
> [!CAUTION]
> Вы будете ковырять железо. Будьте осторожны при вскрытии контроллеров и при обращении с шлейфами.

### Вам понадобится
  - Медиатор
  - Паяльник
  - Флюс
  - Припой
  - Пинцет (для шлейфов)
  - Пасатижи
  - PH00 или PH000 (Philips) отвертки (что влезет)
  - Руки из плеч и трезвую голову

<details>
  <summary>Контроллер Pico 4</summary>

  1. **Вытащите батарейки**
  2. **Используйте медиатор для отщелкивания корпуса**

     <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/1.jpg"/>
     <img height=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/2.jpg"/>
  3. **Просуньте медиатор внутрь и расщелкните корпус до конца**

     <img height=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/3.jpg"/>
  4. **Начните отщелкивать кольцо с другой стороны**

     <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/4.jpg"/>
  5. **Продолжите до кнопки grip**

     <img height=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/5.jpg"/>
  6. **С кнопкой grip чуть сложнее: нужно отгибая сторону слева подсунуть медиатор в щель, образовавшуюся у начала кнопки grip и отщелкнуть**

     <img height=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/6.jpg"/>
  7. **Будьте осторожны со шлейфом рядом с кнопками**

     <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/7.jpg"/>
  8. **Шлейф приклеен двухсторонним скотчем. Аккуратно поднимите шлейф, отклеив его от скотча**

     <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/8.jpg"/>
     <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/9.jpg"/>
  9. **Откройте разъем шлейфа, потяните чуть вверх и от разъема**

     <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/10.jpg"/>

     Должно быть так

     <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/11.jpg"/>
  10. **Вы открыли контроллер**

      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/12.jpg"/>
  11. **Открутите эти 2 винта**

      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/13.jpg"/>
      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/14.jpg"/>
  12. **Вы открутили виновника**

      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/15.jpg"/>
  13. **Нужно выгнуть этот треугольник в сторону от пружинки для надёжного электрического контакта с металлической губкой на плате**

      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/16.jpg"/>

      Должно быть так. В процессе может быть повреждена тонкая часть её можно выравнить пасатижами
      
      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/17.jpg"/>
      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/18.jpg"/>

      Так сойдет
      
      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/19.jpg"/>
  14. **Далее капаем флюса и ставим небольшую каплю припоя**

      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/20.jpg"/>
      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/21.jpg"/>
  15. **Вытяните пружинку. Все должно выглядеть так.**

      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/22.jpg"/>

      До и после

      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/15.jpg"/>
      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/23.jpg"/>
  16. **Время собирать все обратно. Поставте пружинку на место и прикрутите к плате.**

      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/24.jpg"/>
      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/25.jpg"/>

      **Установите стик на нее. Должно быть так.**
      
      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/26.jpg"/>
      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/27.jpg"/>
      <img width=400 src="https://raw.githubusercontent.com/Seva167/PicoThumbstickTouchFix/refs/heads/main/assets/28.jpg"/>

  17. **Подключите шлейф обратно в разъем, закройте разъем, придавливая шлейф к двухстороннему скотчу. Соедините части корпуса вместе.**

      **Готово!**
</details>

<details>
  <summary>Контроллер Pico 4 Ultra</summary>

  **У меня его нет но этот фикс возможен и на нем.**
  
  **Его разборка примерно такая-же если не легче. После вскрытия стик должен быть идентичным, поэтому продолжайте с 10 шага.**
</details>

## Авторы
  - Seva167 - репозиторий и документация
  - HECU FOX - сам фикс