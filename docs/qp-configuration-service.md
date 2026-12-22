# Докер-образ QP.ConfigurationService

## Назначение

Образ содержит приложение QP.ConfigurationService, которое устанавливается вместе с продуктом **QP8.CMS c поддержкой PostgreSQL**. Использование образа описано в [руководстве администратора QP8.CMS c поддержкой PostgreSQL](https://storage.qp.qsupport.ru/qa_official_site/images/downloads/qp8-pg-admin-man.pdf) (в разделе **Установка на Linux**).

## Репозитории

* [DockerHub](https://hub.docker.com/r/qpcms/qp/tags): `qpcms/qp-configuration-service`
* QA Harbor: `registry.quantumart.ru/qp8-cms/configuration-service`

## История тегов (версий)

### 1.2.0.0

* Обновление до .NET 10
* Обновлены nuget-пакеты `Microsoft.AspNetCore.Authentication.JwtBearer`, `Swashbuckle.AspNetCore`
* Обновлены библиотеки NLog до 6.2.2 и `NLog.Web.AspNetCore` до 6.3.0

#### 1.1.1.0

* Обновление библиотек Refit и Microsoft.AspNetCore.Authentication.JwtBearer

### 1.1.0.0

* Обновление до .NET 8 (#176488)

### 1.0.1.0

* изменение манифестов

### 1.0.0.2

* базовая версия
