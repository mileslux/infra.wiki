Создавать и подписывать сертификаты можно через две утилиты: keytool и openssl. Я использовал первую.

1. Сначала создаем сертификат для проекта myprojectname.

`keytool -keystore keystore -genkey -alias myprojectname -keyalg RSA`

Перед созданием сертификата keytool сначала создаст хранилище сертификатов keystore, в которое поместит новый сертификат.

**У keystore и у сертификата при создании должны быть указаны одинаковые пароли.**
В противном случае java будет кидать `java.security.UnrecoverableKeyException: Cannot recover key`

2. Новый сертификат экспортируется в файл myprojectname.crt

'keytool -keystore keystore -export -alias myprojectname -file myprojectname.crt'

3. Затем myprojectname.crt добавляется в хранилище доверенных сертификатов cacerts. Можно либо добавить в java-овское хранилище, как делают во многих примерах, (оно у меня лежит тут'/lib/jvm/java-1.8.0/jre/lib/security'), либо создать новое. Новое создается этой же командой.

'keytool -keystore cacerts -import -alias myprojectname -file myprojectname.crt -trustcacerts'

4. Теперь, в конфигурационном yml файле проекта указывается:
'applicationConnectors:
- type: https
  port: 8443
  keyStorePath: $KEYSTORE_FOLDER/keystore
  keyStorePassword: changeit
  trustStorePath: $CACERTS_FOLDER/cacerts
  keyStorePassword: changeit
  certAlias: myprojectname'

**У меня не получилось заставить конфигурацию интерпретировать относительные пути через $. Указывай абсоюлтные пути.**

Флаг validateCerts: false отключает проверку подписи сертификатов.