## Part 1. Развертывание приложения с помощью Kustomize

- **1. Получил набор виртуальных машин с развернутым кластером.**

**СКРИНШОТ:**

![img](screens/vm.png)

![img](screens/nodes.png)

- **2. Перенес манифесты из предыдущих блоков.**

**СКРИНШОТ:**

![img](screens/manifests.png)

- **3. Установил kustomize на локальной машине.**

**СКРИНШОТ:**

![img](screens/kustom.png)

- **4. Cоздал скелет проекта развертывания с одной базовой конфигурацией (base) и одной оверлейной конфигурацией (production):**

**СКРИНШОТ:**

![img](screens/skelet.png)

- **5. Написал базовые и оверлейные конфигурации для kustomize. В базовых указал сервисы и развертывания, в production добавил конкретные секреты и конфигурационные значения.**

**СКРИНШОТ:**

![img](screens/base.png)

![img](screens/over.png)

- **6. Создал replicas-patch.yaml для оверлей production, который модифицирует количество реплик для деплоймента gateway service до 3 реплик.**

**СКРИНШОТ:**

![img](screens/replica.png)

![img](screens/pods.png)

- **7. Собрал результирующий конфигурационный файл, учитывая оверлей production.**

**СКРИНШОТ:**

![img](screens/product.png)

![img](screens/product1.png)

- **8. Запустил функциональные тесты Postman и удостоверился в работоспособности приложения.**

**СКРИНШОТ:**

![img](screens/postman.png)

## Part 2. Развертывание приложения с помощью Helm

- **1. Установил helm на локальной машине и удостоверился, что этот инструмент имеет валидное подключение к полученному удаленному кластеру Kubernetes.**

**СКРИНШОТ:**

![img](screens/helm.png)

![img](screens/check.png)

- **2. Создал helm-чарты и шаблоны для своего приложения с помощью команды helm create**

- **3. Отредактировал файл values.yaml**

**СКРИНШОТ:**

![img](screens/beforeUP.png)

- **4. Упаковал helm-чарт с помощью команды helm package для создания файла *.tgz, содержащего чарт и его зависимости.**

**СКРИНШОТ:**

![img](screens/pckg.png)

![img](screens/package.png)

- **5. Развернул helm-чарт в кластере Kubernetes с помощью команды helm install. Указал произвольный namespace и release-name.**

**СКРИНШОТ:**

![img](screens/install.png)

- **6. Проверил статус развернутого приложения при помощи команды kubectl get**

**СКРИНШОТ:**

![img](screens/podsH.png)

- **7. Внес одно изменение в values.yaml и выполнил команду helm upgrade.**

**СКРИНШОТ: ДО**

![img](screens/beforeUP.png)

**СКРИНШОТ: ПОСЛЕ**

![img](screens/afterUP.png)

**СКРИНШОТ: ПРИМЕНЕНИЕ ОБНОВЛЕНИЯ**

![img](screens/upg.png)

**СКРИНШОТ: РЕЗУЛЬТАТ ОБНОВЛЕНИЯ**

![img](screens/gateway.png)

- **8. Запустил функциональные тесты Postman и удостоверился в работоспособности приложения.**

**СКРИНШОТ:**

![img](screens/postmanH.png)

