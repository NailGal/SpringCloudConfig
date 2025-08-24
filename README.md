Данный проект состоит из 2-х приложений
ConfigClientApplication - клиентское приложение
ConfigServerApplication - серверное приложение

Доступность конфигураций можно посмотреть через браузер:
http://localhost:8888/config-client/dev
http://localhost:8888/config-client/prod

Приложение открывать http://localhost:8080/property. 
Результат зависит от активного профиля:

Для dev: Working dev

Для prod: Working prod

Активный профиль задается в файле bootstrap.properties
spring.profiles.active=prod - активный профиль prod
spring.profiles.active=dev - активынй профиль dev