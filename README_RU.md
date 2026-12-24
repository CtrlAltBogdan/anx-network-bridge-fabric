# ANX Network Bridge для Fabric

[English](README.md) · Русский

Официальный агент [anx.run](https://anx.run) для серверов на Fabric. Мод сообщает, сколько человек играет, показывает временные
коды проверки в MOTD, учитывает игроков Floodgate и может выдавать награды за голоса.

## Что нужно

- Minecraft с 1.21.1 по 1.21.11 на Java 21 или Minecraft 26.1 и новее на Java 25.
- Fabric Loader 0.16 или новее и [Fabric API](https://modrinth.com/mod/fabric-api).
- Выделенный сервер. Игрокам мод не нужен.
- Код подключения из раздела «Сеть» вашего сервера на anx.run.

Проверено на настоящих серверах: Minecraft 1.21.1, 1.21.11, 26.1.2 и 26.4.1.

## Установка

1. Скачайте JAR со страницы [Releases](https://github.com/CtrlAltBogdan/anx-network-bridge-fabric/releases) или [anx.run/downloads](https://anx.run/downloads#fabric).
2. Сверьте `sha256sum anx-network-bridge-fabric-1.0.0.jar` с суммой на этой странице.
3. Положите JAR в папку `mods/` сервера и перезапустите его.
4. Выполните в консоли `anx pair <код>`. Ключ сохранится в `config/anx-network-bridge/agent.key`.
5. Загляните в `config/anx-network-bridge/config.yml`. Весь сервер считается одним режимом, он записывается как `[local]`.

Не публикуйте `agent.key`. Имена, UUID, IP-адреса и чат игроков мод не отправляет. Никнейм приходит только для награды за голос и
подставляется в команды, которые вы сами написали в `config.yml`.

`anx status` показывает связь, очередь и последнюю ошибку. Команды доступны тем, кому разрешён `/stop`. Если API недоступен, мод
хранит до 10 измерений не старше четырёх минут и потом отправляет их по порядку.

## Сборка

```sh
./gradlew clean build
```

Нужен JDK 25. Версия общего ядра записана в `core.lock`, менять её следует только командой `scripts/update-core.sh vX.Y.Z`.

Лицензия MIT: [LICENSE](LICENSE). Об уязвимостях сообщайте по инструкции [SECURITY.md](SECURITY.md).
