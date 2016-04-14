Лінк на повний [Example](https://drive.google.com/file/d/0B9ntKf0Ww7V5dWw2V1ZWSFBuWkU/view?usp=sharing).

[Лінк](https://developers.google.com/maps/documentation/javascript/tutorial#Map_DOM_Elements) для початку роботи. 
Ініціалізувати радив би не як в прикладі (через посилання), а так:

`google.maps.event.addDomListener(window, 'load', initMap);`

При підключені скріптів краще не юзати async. Наприклад, для підключення і правильної роботи бібліотеки google-maps-utility-library потрібен вже завантажений Google map API.

В мене виникали помилки при підключенні google-maps-utility-library.

Потім краще розібратися з основними [поняттями](https://developers.google.com/maps/documentation/javascript/basics), [елементами](https://developers.google.com/maps/documentation/javascript/controls) і [подіями](https://developers.google.com/maps/documentation/javascript/events).

Для малювання я юзав [Drawing library](https://developers.google.com/maps/documentation/javascript/drawinglayer#drawingmanager_options).

Для написів при наведенні на область юзав [google-maps-utility-library](https://code.google.com/p/google-maps-utility-library-v3/), точніше [MarkerWithLabel](https://code.google.com/p/google-maps-utility-library-v3/).

[Повна документація Google Maps JavaScript API](https://developers.google.com/maps/documentation/javascript/reference).

[Хороший приклад по малюванню на карті](http://gmaps-samples-v3.googlecode.com/svn/trunk/drawing/drawing-tools.html).

Ще [Stack Overflow](http://stackoverflow.com/questions/tagged/google-maps-api-3).