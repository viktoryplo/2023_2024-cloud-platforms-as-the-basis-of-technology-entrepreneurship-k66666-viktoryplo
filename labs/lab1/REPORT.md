# Лабораторная работа №1. Обзор Google Cloud и исследование основных сервисов

## Цель работы

Ознакомиться с основными возможностями Google Cloud, базовыми механизмами IAM, Compute Engine и Cloud Storage.

## Ход работы

### 1. Создание service account

В проекте Google Cloud был создан service account `vplotnikova-sa-lab1`. Для выполнения операций с Cloud Storage ему была назначена роль `Storage Admin`.

![Service account с ролью Storage Admin](images/01-service-account-roles.png)

### 2. Создание виртуальной машины

Создана минимальная виртуальная машина `vplotnikova-sa-lab1` в регионе `us-central1`. В качестве типа машины выбран `e2-micro`, а в provisioning model выбран режим `Spot`, чтобы снизить стоимость ресурса.

![Настройка виртуальной машины](images/02-vm-configuration.png)

![Выбор e2-micro и Spot](images/03-machine-type-spot.png)

### 3. Работа с Cloud Storage через gcloud

Через SSH-in-browser на виртуальной машине была задана переменная с адресом бакета и выполнен просмотр содержимого бакета. После этого три файла были скопированы на VM командами `gcloud storage cp`. Команда `ls -lah` подтвердила, что файлы находятся в локальной директории виртуальной машины.

```bash
BUCKET="gs://lab1-bucket-itmo"
gcloud storage ls "${BUCKET}/"
gcloud storage cp "${BUCKET}/pic1.jpg" .
gcloud storage cp "${BUCKET}/pic2.jpg" .
gcloud storage cp "${BUCKET}/pic3.jpeg" .
ls -lah
```

![Копирование файлов из бакета на VM](images/04-copy-files-from-bucket.png)

### 4. Изменение прав доступа

После проверки копирования роль service account была изменена: вместо `Storage Admin` была назначена роль `Compute Viewer`. Эта роль дает доступ только на просмотр ресурсов Compute Engine и не содержит разрешений на чтение объектов Cloud Storage.

![Замена роли на Compute Viewer](images/05-role-changed-to-compute-viewer.png)

При повторной попытке работы с объектами Cloud Storage такая учетная запись уже не должна иметь достаточных прав для копирования файлов, потому что доступ к данным бакета управляется разрешениями Storage, а не Compute Engine.

### 5. Удаление созданных ресурсов

После выполнения лабораторной работы созданные ресурсы были удалены, чтобы не оставлять платные сервисы в проекте. На скриншоте показано удаление созданной виртуальной машины вместе с загрузочным диском.

![Удаление виртуальной машины](images/06-delete-vm.png)

## Вывод

В ходе работы были изучены базовые сервисы Google Cloud: IAM, Compute Engine и Cloud Storage. Service account позволяет управлять доступом приложения или виртуальной машины к облачным ресурсам без использования личной учетной записи пользователя. Роль `Storage Admin` дает права на работу с объектами в бакете, а `Compute Viewer` относится только к Compute Engine и не подходит для копирования данных из Cloud Storage. Также было показано, что VM в режиме Spot подходит для временных учебных задач, так как дешевле обычной VM, но может быть остановлена облачной платформой.
