Да. Следующая тема будет **объединённой**: «Доступ и абонентское оборудование: Eltex, SNR, Raisecom, Huawei OLT/ONT». Она соберёт часто встречающиеся проверки вместо отдельных маленьких разделов по каждому вендору. В рабочей таблице уже есть Eltex LTP-4X, ONT, SNR, Raisecom и Huawei — это подходящая основа для общего модуля. [ppl-ai-file-upload.s3.amazonaws](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/2176523595/9dc47da9-dea1-42f2-a28f-0d9870e624b0/poleznye_komandy_s_vendorami.xlsx?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Checksum-Mode=ENABLED&X-Amz-Credential=ASIA2F3EMEYEYXEGDYVJ%2F20261201%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20261201T073836Z&X-Amz-Expires=2926&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGgaCXVzLWVhc3QtMSJHMEUCIQDYVV0W%2BGzdc2LsaB4Xmx04G0fuCrkqmti4jbq%2BqXWDGAIgE3tUFm90vgfD7Y8QOShlbR7S%2Bv0IITd9oc4xJ7%2Bm8fUqgAUIMBABGgw2OTk3NTMzMDk3MDUiDBIgdcBobh2xSnpnairdBBOxKU98nFxUPH8V1AYTzWVmhM%2FtkgaqRR%2F9IzIp%2Fe3CRmpnNozxUbDzlJs1Ns4fVJcr7JSEX5Hs884VRB4h6iM6rP6swsffX1U3aUAPHt%2F1tWBbtac%2BWw6zixqYxs%2BIq1%2BUjvGVQx%2F32%2FUPjLQPh5WyWOtbSmdMGPRXO4pADnsog%2BLhy75qERhUAcm03q1cLDVM9Ezy6edWO8XOsJc2uu4bYIc4vF2g5XtyrxcQQaQSOf0A4rB3%2Fn635qM5UnyDETC%2F4LhsSrQPEpWhciXtOWAQJsPVrwnuGfSVqZWU8ka9PuP5nZMBnd%2FRu1IyXMXVEmgUpyRoOoLMzcxCOl1Fdf9JtgexfVkEFFLfA4lUGSgG%2F0rzkAYRWvSuxDD0bRV7jwUABJW%2BlzmynkD%2FpVA6Li8z8ZsZH1hvsJPmSwS57qTcrCU7DEKfRpNx9%2FVB6kA7nHCb2eUyD0yi6Scd1aOdwMFUIG3LcYtBQ3sNcfjyhMZH6jlM02zSJbdG6Q4hNmriJ%2BS6OcEjmywGKN8IkOvSMkFBGZRIx1a62T4tG95jSq8CRY9cc1LuDUVoHuXzzufSk25s8TKCmAwv42%2FkDzV9ZkE92CJS1F9cJrP%2FRIDUyzA5vXuZ4liGjS1HgQIiy8KQDJUQ4PaVz5nrWc%2FPYFTq2OYWQa0pkGng%2Fc8l%2B7laEdmS%2FbhHk7qtOMeyMjLMbKRyMfLh%2F9c0T729aqOAePbIOm1Ox%2FgZjrWprvGy8bEaBWdYqcrQwpGruXPZmmXAO4jyzve4J6v3qcfEyLGOE9nPKpMrfb1HCEIgNXV4pDSmMJfuudgGOpgBk772vzFmSJP2p1ZlIOd3YRElz%2F%2B9DkXrGwaOCtBduKUsjub8KeZsvzBQZRTWiXhvI%2Byve0Hb0ToEon%2FOl4zmks2C%2BUjaPgXIO2NNMMdVHCwXSAK05AQukCJm3YBHr4w9fdX6jSEOj5d7WavqCJJmVyPpt2548fP%2BUiwxJ9WTzoPZHrcfW8kJ9nbfrRwvDfVCesW%2BexgIvh8%3D&X-Amz-SignedHeaders=host&x-id=GetObject&X-Amz-Signature=37af92db34b73359b6f21e7983ee4cc6b56b8cc0f57765c171479d1d5374bc1a)

## Как объединяем

| Отдельная тема | Решение |
|---|---|
| Eltex | Включить в общий модуль доступа |
| SNR | Включить в общий модуль доступа |
| Raisecom | Уже есть отдельная базовая тема; в общем модуле оставить только кросс-вендорные проверки |
| Huawei OLT/ONT | Включить в общий модуль доступа |
| GPON | Не дублировать: существующий раздел GPON остаётся отдельным |

То есть новый модуль будет называться **«Доступ и абонентское оборудование: Eltex, SNR, Raisecom, Huawei»**. В нём — общая логика диагностики: OLT/ONT, Ethernet-порт, VLAN, MAC, оптика, ошибки и сценарий «нет линка / нет интернета».

## Куда вставить

Найдите конец темы `cisco-asr-basics`:

```javascript
id: 'cisco-asr-basics',
```

Прокрутите до закрывающей конструкции:

```javascript
  ]
});
```

Сразу после неё вставьте блок ниже.

## Модуль: доступ и абонентское оборудование

```javascript
D({
  id: 'access-equipment',
  s: 'mpls',
  title: 'Доступ и абонентское оборудование: Eltex, SNR, Raisecom, Huawei',
  sum: 'Общая диагностика OLT, ONT, Ethernet-портов, VLAN, MAC-таблиц, оптики и типовых проблем доступа.',
  kw: ['Eltex', 'LTP', 'ONT', 'OLT', 'SNR', 'Raisecom', 'Huawei', 'GPON', 'оптика', 'оптический модуль', 'VLAN', 'MAC', 'нет линка', 'нет интернета', 'абонент', 'доступ'],
  ch: [
    ['Общий порядок', `
      <h4>Перед диагностикой</h4>
      ${OL([
        'Определите тип оборудования: OLT, ONT, коммутатор доступа или маршрутизатор.',
        'Определите производителя, модель и версию ПО.',
        'Уточните, на каком участке возникла проблема: у абонента, на OLT, на агрегации или в транспортной сети.',
        'Проверьте, работает ли линк и есть ли регистрация ONT.',
        'Проверьте VLAN, MAC-таблицу и ошибки интерфейсов.',
        'Проверьте IP-адресацию, маршруты и прохождение трафика.'
      ])}
      ${N('warn', 'Не смешивайте команды', '<p>Команды Eltex, SNR, Raisecom и Huawei различаются. Не применяйте команду одного производителя к оборудованию другого без проверки документации конкретной модели и версии ПО.</p>')}
    `],
    ['Eltex OLT и ONT', `
      <h4>Проверка ONT</h4>
      <p>В рабочем примере используется Eltex LTP-4X. Проверка начинается с состояния ONT и её интерфейсов.</p>
      ${C('Eltex LTP-4X', `
show interface ont 0-7 online`)}
      <h4>Проверка состояния ONT</h4>
      ${C('Eltex LTP-4X', `
show interface ont 41 state`)}
      <h4>MAC-таблица</h4>
      ${C('Eltex LTP-4X', `
show interfaces mac-address front-port 0`)}
      <h4>VLAN</h4>
      ${C('Eltex LTP-4X', `
show interfaces vlans front-port 0`)}
      ${N('info', 'Интерпретация', '<p>Если ONT не в состоянии online, проверяйте оптический линк, уровень сигнала, регистрацию ONT, питание и конфигурацию на OLT. Если ONT online, но интернета нет, проверяйте VLAN, MAC-таблицу, IP-адресацию и маршрутизацию.</p>')}
    `],
    ['SNR', `
      <h4>Проверка интерфейса</h4>
      ${C('SNR', `
show int ethernet st`)}
      <h4>MAC-таблица</h4>
      ${C('SNR', `
show mac-address-table interface ethernet 1/0/3`)}
      ${N('note', 'Версия ПО', '<p>Синтаксис SNR зависит от модели и версии ПО. Перед использованием команды на другом устройстве сверяйте её с документацией конкретной модели.</p>')}
      <h4>Интерпретация</h4>
      ${UL([
        'Если интерфейс down, проверяйте кабель, порт, питание и удалённое устройство.',
        'Если MAC отсутствует, проверяйте VLAN, состояние порта и наличие трафика от клиента.',
        'Если MAC есть, а трафик не проходит, проверяйте IP-адресацию, маршруты, ACL и MTU.'
      ])}
    `],
    ['Raisecom', `
      <h4>Проверка интерфейса</h4>
      ${C('Raisecom', `
show interface port 9
show interface port 10`)}
      <h4>MAC-таблица</h4>
      ${C('Raisecom', `
show mac-address-table l2-address port 10
show mac-address-table l2-address vlan 2502`)}
      <h4>Логи</h4>
      ${C('Raisecom', `
show logging file`)}
      ${N('info', 'Интерпретация', '<p>Проверяйте состояние порта, ошибки, VLAN и MAC-таблицу. Логи помогают сопоставить время события с изменением состояния интерфейса или VLAN.</p>')}
    `],
    ['Huawei OLT и оптика', `
      <h4>Проверка интерфейса</h4>
      ${C('Huawei VRP', `
display interface brief
display interface XGigabitEthernet 2/0/16
display current-configuration interface GigabitEthernet 5/0/9`)}
      <h4>Оптический модуль</h4>
      ${C('Huawei VRP', `
display transceiver diagnosis interface XGigabitEthernet 0/0/12
display optical-module extend information interface GigabitEthernet 4/1/4`)}
      <h4>MAC-таблица</h4>
      ${C('Huawei VRP', `
display mac-address vlan 3457
display mac-address vlan 3457 include 00:11:22:33:44:55`)}
      ${N('warn', 'Оптика', '<p>Показатели оптического модуля зависят от типа трансивера, скорости, длины волны и модели оборудования. Не сравнивайте значения разных типов модулей между собой без учёта их характеристик.</p>')}
    `],
    ['Типовые проблемы', `
      <h4>Нет линка у абонента</h4>
      ${OL([
        'Проверьте состояние ONT или Ethernet-порта.',
        'Проверьте оптический уровень, если используется GPON.',
        'Проверьте питание ONT и физический кабель.',
        'Проверьте VLAN и MAC-таблицу на OLT.',
        'Проверьте порт агрегации и транспортный участок.',
        'Проверьте IP-адресацию и маршруты.'
      ])}
      <h4>ONT online, но интернета нет</h4>
      ${OL([
        'Проверьте VLAN на ONT и OLT.',
        'Проверьте MAC-таблицу.',
        'Проверьте IP-адресацию и DHCP.',
        'Проверьте маршрут и обратный маршрут.',
        'Проверьте ACL, NAT и MTU.',
        'Проверьте прохождение трафика ping и traceroute.'
      ])}
      <h4>Растут ошибки на порту</h4>
      ${OL([
        'Проверьте тип ошибок: CRC, input errors, output errors, drops, discards.',
        'Проверьте кабель, разъёмы, оптический модуль и длину линии.',
        'Проверьте согласование скорости и duplex.',
        'Проверьте, не перегружен ли порт.',
        'Сопоставьте рост ошибок с временем начала проблемы.'
      ])}
      ${N('crit', 'Важно', '<p>Рост ошибок указывает на участок, который нужно проверить, но не доказывает конкретную причину. Сопоставляйте счётчики с состоянием интерфейса, оптикой, VLAN, MAC-таблицей и временем возникновения проблемы.</p>')}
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
   - `raisecom-basics`;
   - `cisco-asr-basics`;
   - `access-equipment`.
5. Проверьте, что GPON и FTTB по-прежнему открываются.

Следующий большой объединённый модуль — **«Диагностика L2: VLAN, MAC, Bridge, ошибки интерфейсов»**. Он объединит проверки VLAN, MAC-таблиц, Bridge, порт-секьюрити, loopback, broadcast storm, CRC и drops для разных производителей. После него добавим **«Возможные проблемы»** и **«Обозначения услуг»**. [ppl-ai-file-upload.s3.amazonaws](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/2176523595/9dc47da9-dea1-42f2-a28f-0d9870e624b0/poleznye_komandy_s_vendorami.xlsx?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Checksum-Mode=ENABLED&X-Amz-Credential=ASIA2F3EMEYEYXEGDYVJ%2F20261201%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20261201T073836Z&X-Amz-Expires=2926&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGgaCXVzLWVhc3QtMSJHMEUCIQDYVV0W%2BGzdc2LsaB4Xmx04G0fuCrkqmti4jbq%2BqXWDGAIgE3tUFm90vgfD7Y8QOShlbR7S%2Bv0IITd9oc4xJ7%2Bm8fUqgAUIMBABGgw2OTk3NTMzMDk3MDUiDBIgdcBobh2xSnpnairdBBOxKU98nFxUPH8V1AYTzWVmhM%2FtkgaqRR%2F9IzIp%2Fe3CRmpnNozxUbDzlJs1Ns4fVJcr7JSEX5Hs884VRB4h6iM6rP6swsffX1U3aUAPHt%2F1tWBbtac%2BWw6zixqYxs%2BIq1%2BUjvGVQx%2F32%2FUPjLQPh5WyWOtbSmdMGPRXO4pADnsog%2BLhy75qERhUAcm03q1cLDVM9Ezy6edWO8XOsJc2uu4bYIc4vF2g5XtyrxcQQaQSOf0A4rB3%2Fn635qM5UnyDETC%2F4LhsSrQPEpWhciXtOWAQJsPVrwnuGfSVqZWU8ka9PuP5nZMBnd%2FRu1IyXMXVEmgUpyRoOoLMzcxCOl1Fdf9JtgexfVkEFFLfA4lUGSgG%2F0rzkAYRWvSuxDD0bRV7jwUABJW%2BlzmynkD%2FpVA6Li8z8ZsZH1hvsJPmSwS57qTcrCU7DEKfRpNx9%2FVB6kA7nHCb2eUyD0yi6Scd1aOdwMFUIG3LcYtBQ3sNcfjyhMZH6jlM02zSJbdG6Q4hNmriJ%2BS6OcEjmywGKN8IkOvSMkFBGZRIx1a62T4tG95jSq8CRY9cc1LuDUVoHuXzzufSk25s8TKCmAwv42%2FkDzV9ZkE92CJS1F9cJrP%2FRIDUyzA5vXuZ4liGjS1HgQIiy8KQDJUQ4PaVz5nrWc%2FPYFTq2OYWQa0pkGng%2Fc8l%2B7laEdmS%2FbhHk7qtOMeyMjLMbKRyMfLh%2F9c0T729aqOAePbIOm1Ox%2FgZjrWprvGy8bEaBWdYqcrQwpGruXPZmmXAO4jyzve4J6v3qcfEyLGOE9nPKpMrfb1HCEIgNXV4pDSmMJfuudgGOpgBk772vzFmSJP2p1ZlIOd3YRElz%2F%2B9DkXrGwaOCtBduKUsjub8KeZsvzBQZRTWiXhvI%2Byve0Hb0ToEon%2FOl4zmks2C%2BUjaPgXIO2NNMMdVHCwXSAK05AQukCJm3YBHr4w9fdX6jSEOj5d7WavqCJJmVyPpt2548fP%2BUiwxJ9WTzoPZHrcfW8kJ9nbfrRwvDfVCesW%2BexgIvh8%3D&X-Amz-SignedHeaders=host&x-id=GetObject&X-Amz-Signature=37af92db34b73359b6f21e7983ee4cc6b56b8cc0f57765c171479d1d5374bc1a)
