Следующая тема — **Raisecom** (`raisecom-basics`). Вставляйте её **сразу после закрывающего `});` темы `mikrotik-basics`**. В рабочей таблице подтверждены команды `show version risecom`, `show interface port`, `show mac-address-table l2-address` и `show logging file`; остальные возможности оставляю без догадок. [ppl-ai-file-upload.s3.amazonaws](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/2176523595/9dc47da9-dea1-42f2-a28f-0d9870e624b0/poleznye_komandy_s_vendorami.xlsx?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Checksum-Mode=ENABLED&X-Amz-Credential=ASIA2F3EMEYE34S3P5VC%2F20261130%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20261130T121803Z&X-Amz-Expires=3378&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFUaCXVzLWVhc3QtMSJHMEUCIDhteNG2xUmpiWNlVL7AUpZdlGAUc07oAefZDzRIREFVAiEAmoI3XNOB7xxp2L%2F19ptiSUJ5fGx3A8e65wKFu8y8bOcqgAUIHRABGgw2OTk3NTMzMDk3MDUiDF6d4RY%2B47%2BleYle7irdBIiBqz9qkpz6HP51HADaR8jj1WheCfqw82wI20gEPEA9pWXt%2BywlkCCZWzo4rQMtPTS7zPBU3o%2F1No9dqJkURFU%2FEC7T2R8JEraIjUBLKL26MVMgFdrs0H0o6t%2B%2FiWjiUFmAtchVFYppla4xPU74PUYjhCX9ZH7sCbB6E2tDhQ9zhgXMopIUuxRR%2B%2FzfSMwutPdP3h9WrtBW6ridIdf%2BXR8YE9HBuHNyPEzoNrW2YANzbdIx6mKun7QohWWpNThGs4Dh5SHyIqRmxfFAIpduIrhV1sN2o58PVWryOcvaLjkZOLB6DdHgGikm8jObyOHbrpQhExq65Cr8H9ITwRVhvXM2XLZgnRl3HSuuNrMFcfPEc6Rs8UyjM3%2BudGQEsIs2TjSIRxHBrpogBniwom4ml5gOvJLdcU9I9jgLy8qIwBzXIgx%2FjTSN%2BF9CmwxJZh9cH6MRuwyRePcv9ZedX1l9OGVQKdMIr2rIYXogxw3d8L3Bt9k3hXhOTW3tsywjXqMKDN3CzUnYaMz2qdg3Syzx900KiRXkmCRIFfhelsxIXk5SGcEOahkSm8iXrqv%2FUWkCyypjNQQwozrYrKUUXwifC6%2FEdZBpq2XXDSbiCAW5tLlq%2BZwcf5uPQU3nB%2BnICv3i2%2FFwJfvZUNPsSAzJwkIH6sTd81QMJyOWDO1GVRiTl4mzPN78wIxgjWG3G1ghIIVFRMKF4YFCo1R1iEwkK3gzbMG5SNB9U44mcm0RuHi7fPln%2FJv8e7SCIaC%2BEtiuRyjloCQjFMoqL8aIVOpT7Y0e8PcU1IqdLVNPk5ygecYMMNrRtdgGOpgB4KVzeVTmg2PLYubFfA5Pr%2FgImnYAg%2F0%2BhESmjjTdQosnFpJ9hsf9Oz9AJ25d%2FQxPSS8iEhHvcPfu2vkT3n7C%2BY1vN1C5Go7SvMtpfTKW5h5qxTdMKO49Z4P5Gwz8wnR3GDfD7DHvk9fkxwScbvzIsdE1O7EfXPxCWs0Z4IeBwDwefmX5BLYdbUQzdVlI30ylbSX0%2BXADn78%3D&X-Amz-SignedHeaders=host&x-id=GetObject&X-Amz-Signature=93a395ded5cc99bcc69479aab9cda8c1622f6500b88793ce77dc6adbebdfe1bc)

## Куда вставить

Найдите:

```javascript
id: 'mikrotik-basics',
```

Прокрутите до конца объекта:

```javascript
  ]
});
```

Сразу после этой строки вставьте блок ниже.

## Модуль: Raisecom

```javascript
D({
  id: 'raisecom-basics',
  s: 'mpls',
  title: 'Raisecom: базовая диагностика',
  sum: 'Проверка версии ПО, интерфейсов, MAC-таблицы, VLAN, логов и состояния сервисных портов.',
  kw: ['Raisecom', 'show version risecom', 'show interface port', 'show mac-address-table', 'l2-address', 'VLAN', 'логи', 'show logging file', 'сервисный порт', 'диагностика Raisecom'],
  ch: [
    ['Подключение и версия ПО', `
      <h4>Перед диагностикой</h4>
      ${OL([
        'Определите модель устройства.',
        'Подключитесь через утверждённый корпоративный механизм.',
        'Проверьте версию ПО.',
        'Соберите состояние интерфейсов и логов до внесения изменений.'
      ])}
      <h4>Версия ПО</h4>
      ${C('Raisecom', `
show version risecom`)}
      ${N('warn', 'Версия ПО', '<p>Синтаксис и доступные команды могут зависеть от модели и версии ПО Raisecom. Перед использованием команды на другом устройстве сверяйте её с документацией конкретной модели.</p>')}
    `],
    ['Интерфейсы', `
      <h4>Просмотр интерфейса</h4>
      ${C('Raisecom', `
show interface port 9
show interface port 10`)}
      <h4>Что проверить</h4>
      ${UL([
        'Состояние порта.',
        'Скорость и duplex.',
        'Наличие ошибок.',
        'Счётчики входящего и исходящего трафика.',
        'VLAN и режим порта, если они отображаются в выводе.'
      ])}
      ${N('info', 'Интерпретация', '<p>Если порт в состоянии down, проверяйте кабель, оптический модуль, удалённый порт, питание и согласование. Если порт up, но трафик не проходит, переходите к VLAN, MAC-таблице, маршрутизации и счётчикам ошибок.</p>')}
    `],
    ['MAC-таблица и VLAN', `
      <h4>Поиск MAC по порту</h4>
      ${C('Raisecom', `
show mac-address-table l2-address port 10`)}
      <h4>Поиск MAC по VLAN</h4>
      ${C('Raisecom', `
show mac-address-table l2-address vlan 2502`)}
      <h4>Поиск MAC по порту и VLAN</h4>
      ${C('Raisecom', `
show mac-address-table l2-address vlan 2502
show mac-address-table l2-address port 1`)}
      <h4>Интерпретация</h4>
      ${T(['Наблюдение', 'Возможный вывод', 'Следующее действие'], [
        ['MAC есть на ожидаемом порту', 'L2-связность присутствует', 'Проверять VLAN, маршруты и сервис'],
        ['MAC отсутствует', 'Устройство не отправляет трафик, порт или VLAN настроены неверно', 'Проверить линк, VLAN, порт и удалённое устройство'],
        ['MAC на другом порту', 'Трафик проходит через другой участок', 'Проверить топологию, Bridge/VLAN и путь трафика'],
        ['MAC есть, но услуга не работает', 'Проблема вероятнее в L3, маршрутизации или сервисе', 'Проверить IP, маршруты, ACL и MTU']
      ])}
      ${N('note', 'Важно', '<p>MAC-таблица показывает, через какой порт устройство доступно на канальном уровне. Она не заменяет проверку IP-адресации, маршрутов и прохождения трафика.</p>')}
    `],
    ['Логи', `
      <h4>Просмотр логов</h4>
      ${C('Raisecom', `
show logging file`)}
      <h4>Что искать</h4>
      ${UL([
        'Изменения состояния порта.',
        'Ошибки интерфейса.',
        'События VLAN.',
        'Сообщения о перезагрузке или сбоях.',
        'События, совпадающие по времени с началом проблемы.'
      ])}
      ${N('warn', 'Интерпретация логов', '<p>Логи помогают установить время события и сузить круг причин, но не заменяют диагностику. Сопоставляйте их с состоянием интерфейсов, MAC-таблицей, VLAN и результатами ping.</p>')}
    `],
    ['Сценарий диагностики', `
      <h4>Проблема: нет трафика через порт Raisecom</h4>
      ${OL([
        'Проверьте версию ПО.',
        'Проверьте состояние нужного порта.',
        'Проверьте ошибки и счётчики интерфейса.',
        'Проверьте, есть ли MAC-адрес на порту.',
        'Проверьте MAC-адрес в нужном VLAN.',
        'Проверьте VLAN и принадлежность порта.',
        'Проверьте логи на события, совпадающие по времени.',
        'Если MAC есть, а трафик не проходит, проверяйте IP-адресацию, маршруты, ACL и MTU.'
      ])}
      ${N('info', 'Результат', '<p>После каждого шага фиксируйте команду, вывод и вывод. Это позволяет определить, на каком участке возникла проблема: клиент, порт Raisecom, VLAN, L2-транспорт или маршрутизация.</p>')}
    `]
  ],
  src: []
});
```

## После вставки

1. Сохраните файл.
2. Обновите страницу с `Ctrl + F5`.
3. Откройте **MPLS L3VPN**.
4. Проверьте порядок:
   - `mpls-case`;
   - `mpls-basics`;
   - `mpls-bgp`;
   - `mpls-mtu`;
   - `mpls-channel`;
   - `mikrotik-basics`;
   - `raisecom-basics`.
5. Проверьте, что GPON и FTTB по-прежнему открываются.

Следующий модуль — **Cisco ASR**. В рабочей таблице уже встречаются `autotelnet asrnat`, `show ip access ... include ...` и `PPPtelnet ... vrf ...`; для корректного раздела нужно будет разделить **Cisco ASR 9000 / IOS XR** и **Cisco ASR 1000 / IOS XE**, поскольку это разные операционные системы с разным синтаксисом. [ppl-ai-file-upload.s3.amazonaws](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/2176523595/9dc47da9-dea1-42f2-a28f-0d9870e624b0/poleznye_komandy_s_vendorami.xlsx?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Checksum-Mode=ENABLED&X-Amz-Credential=ASIA2F3EMEYE34S3P5VC%2F20261130%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20261130T121803Z&X-Amz-Expires=3378&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFUaCXVzLWVhc3QtMSJHMEUCIDhteNG2xUmpiWNlVL7AUpZdlGAUc07oAefZDzRIREFVAiEAmoI3XNOB7xxp2L%2F19ptiSUJ5fGx3A8e65wKFu8y8bOcqgAUIHRABGgw2OTk3NTMzMDk3MDUiDF6d4RY%2B47%2BleYle7irdBIiBqz9qkpz6HP51HADaR8jj1WheCfqw82wI20gEPEA9pWXt%2BywlkCCZWzo4rQMtPTS7zPBU3o%2F1No9dqJkURFU%2FEC7T2R8JEraIjUBLKL26MVMgFdrs0H0o6t%2B%2FiWjiUFmAtchVFYppla4xPU74PUYjhCX9ZH7sCbB6E2tDhQ9zhgXMopIUuxRR%2B%2FzfSMwutPdP3h9WrtBW6ridIdf%2BXR8YE9HBuHNyPEzoNrW2YANzbdIx6mKun7QohWWpNThGs4Dh5SHyIqRmxfFAIpduIrhV1sN2o58PVWryOcvaLjkZOLB6DdHgGikm8jObyOHbrpQhExq65Cr8H9ITwRVhvXM2XLZgnRl3HSuuNrMFcfPEc6Rs8UyjM3%2BudGQEsIs2TjSIRxHBrpogBniwom4ml5gOvJLdcU9I9jgLy8qIwBzXIgx%2FjTSN%2BF9CmwxJZh9cH6MRuwyRePcv9ZedX1l9OGVQKdMIr2rIYXogxw3d8L3Bt9k3hXhOTW3tsywjXqMKDN3CzUnYaMz2qdg3Syzx900KiRXkmCRIFfhelsxIXk5SGcEOahkSm8iXrqv%2FUWkCyypjNQQwozrYrKUUXwifC6%2FEdZBpq2XXDSbiCAW5tLlq%2BZwcf5uPQU3nB%2BnICv3i2%2FFwJfvZUNPsSAzJwkIH6sTd81QMJyOWDO1GVRiTl4mzPN78wIxgjWG3G1ghIIVFRMKF4YFCo1R1iEwkK3gzbMG5SNB9U44mcm0RuHi7fPln%2FJv8e7SCIaC%2BEtiuRyjloCQjFMoqL8aIVOpT7Y0e8PcU1IqdLVNPk5ygecYMMNrRtdgGOpgB4KVzeVTmg2PLYubFfA5Pr%2FgImnYAg%2F0%2BhESmjjTdQosnFpJ9hsf9Oz9AJ25d%2FQxPSS8iEhHvcPfu2vkT3n7C%2BY1vN1C5Go7SvMtpfTKW5h5qxTdMKO49Z4P5Gwz8wnR3GDfD7DHvk9fkxwScbvzIsdE1O7EfXPxCWs0Z4IeBwDwefmX5BLYdbUQzdVlI30ylbSX0%2BXADn78%3D&X-Amz-SignedHeaders=host&x-id=GetObject&X-Amz-Signature=93a395ded5cc99bcc69479aab9cda8c1622f6500b88793ce77dc6adbebdfe1bc)
