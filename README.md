Следующая тема — **«Диагностика L2: VLAN, MAC, Bridge и ошибки интерфейсов»** (`l2-diagnostics`). Она объединяет кросс-вендорные проверки канального уровня: VLAN, MAC-таблицу, Bridge, ошибки, drops и discards. Вставляйте её **сразу после закрывающего `});` темы `access-equipment`**. [ppl-ai-file-upload.s3.amazonaws](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/2176523595/9dc47da9-dea1-42f2-a28f-0d9870e624b0/poleznye_komandy_s_vendorami.xlsx?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Checksum-Mode=ENABLED&X-Amz-Credential=ASIA2F3EMEYE4BNHHE2H%2F20261201%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20261201T074723Z&X-Amz-Expires=3424&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGgaCXVzLWVhc3QtMSJHMEUCID9j1svyOy%2FLhZ%2FvMsxoyj23pSl0jaIgKQ2Vu%2FIkzScKAiEA3Hc%2FtC8RcndPUynGpVcYVhAdPa9A%2BPjAw%2FqxuZdSSpMqgAUIMBABGgw2OTk3NTMzMDk3MDUiDA%2BNVD17ORe%2BT5w%2FDyrdBOrGxXC4zJndT0uZNm01fxa9lQNpr3%2Fuad%2BXYflwUhlsPN75D1%2B74QoGooYr7WChjGx6PxVzcyb1%2BXRkK5V50TZb1zq%2B5srtmQTZzNZZ0kLna%2B2K5aFqzJqYrSOFRixiWeHthYtpil%2FOseXoL2602tI5CHc8OzwdBVzQOwoXuuYqFlJj2vTfw2zZ6UB1htl%2Fj%2BwLdHNPbIM0%2F60EC%2BD37bYJrwPbsr02aFABv3WLtYwe3UQXqEPAgZFQxw2wTwyYDBXPNcThy%2FL%2BQmRxj3%2BGB8mJbTI1MAN3lAzNZLzxN%2BAPbbbzT8JTVtw6IempTVQJETj648PkQtAbzBn0sD3WuZUpb8A%2FCMekHAuCNKx6R%2Fi%2B%2BgxxhELhzfECzy8RXQGZ8KIxZmOnpmYkm8q4UVAGGiuGCwfQC2VLskA4gFKpO3FXdhQLTiuKibCKW8ro167KiN6ToDRdaUJ%2FIwivHyJ4yKzuhb4smTvG6uiJGd6bT80Dy%2BrCTpBDcDWumr9i%2BCyB08ZC5t5Xt4LbWjFAXkPzCKHAdOKwwviTuS%2FqaPTYRSW7nWdCjNRcz63VvQVOOiN66dW%2BfPDBarZ8Guaz9Af4a0Gu7u%2FLe%2FQX8liWh9u5Ca14RkX%2B%2FhslRSs%2Bb6WXqJhEgqQvAFzeBQj%2Fe2xLS%2FPtHGVBs%2By%2FisPuy%2F%2FWBC3p3h1JvkHd0KJ4l6tIendkdRM2A4fy1BC5YjDbfdTkwBkt1JMZL6jM5FNw95LJ3toIvrfdbEyww2qYGk3f4SwmfI4PLtTgbX1%2FQ%2FyoXLfWZDiz5%2Fz2sT7O9itBRn0T2O8VMJj2udgGOpgB62IplGV3zcrW2c3JNxifmk0axEkxo%2Fn8dATY9gG1LmPEWJ5%2FxiZbSGGJalCXWSgXOeB9A4PWQfa2QO%2FbEFfYHoBQbs7M1xdrtx%2BIT5VZv3qzfsP5lBbhxL5SCImQaRMJp4lhUDHS30VScAw9%2F6o14jAj5kSWPrv8dN%2FhJD7Uv3bTif80BXdFr1HCxFk2LGmhCgvylqX2vOk%3D&X-Amz-SignedHeaders=host&x-id=GetObject&X-Amz-Signature=d3b0b29175f221f2b00bd52ededd28ed3ef1537e96edc5e8d7d53aadf6ce5dd6)

## Куда вставить

Найдите:

```javascript
id: 'access-equipment',
```

Прокрутите до конца объекта:

```javascript
  ]
});
```

Сразу после этой строки вставьте блок ниже.

## Модуль: диагностика L2

```javascript
D({
  id: 'l2-diagnostics',
  s: 'mpls',
  title: 'Диагностика L2: VLAN, MAC, Bridge и ошибки интерфейсов',
  sum: 'Проверка VLAN, MAC-таблиц, Bridge, состояния портов, ошибок, drops и discards на оборудовании разных производителей.',
  kw: ['L2', 'VLAN', 'MAC', 'MAC-таблица', 'Bridge', 'bridge port', 'interface', 'CRC', 'drops', 'discards', 'ошибки интерфейса', 'port security', 'loopback', 'broadcast storm', 'диагностика VLAN'],
  ch: [
    ['Общий порядок', `
      <h4>Когда применять</h4>
      ${UL([
        'Ping до соседа не проходит.',
        'Есть IP-адресация, но нет ARP.',
        'MAC-адрес не отображается в таблице.',
        'Интерфейс up, но трафик не проходит.',
        'Есть подозрение на проблему VLAN или Bridge.',
        'Растут ошибки, drops или discards на интерфейсе.'
      ])}
      <h4>Последовательность</h4>
      ${OL([
        'Проверьте состояние интерфейса.',
        'Проверьте скорость и duplex.',
        'Проверьте VLAN или bridge-domain.',
        'Проверьте MAC-таблицу.',
        'Проверьте, через какой порт доступен MAC.',
        'Проверьте ошибки, drops и discards.',
        'Проверьте Bridge, если он используется.',
        'Проверьте, не заблокирован ли порт.',
        'Проверьте физический уровень: кабель, оптику, трансивер.'
      ])}
      ${N('warn', 'Не делайте преждевременных выводов', '<p>Отсутствие MAC или ARP не доказывает неисправность канала. Сначала определите, отправляет ли соседнее устройство трафик, корректны ли VLAN и IP-адресация, находится ли порт в Bridge и не заблокирован ли он.</p>')}
    `],
    ['VLAN', `
      <h4>Huawei VRP</h4>
      ${C('Huawei VRP', `
display vlan
display vlan 100
display port vlan GigabitEthernet0/0/1
display current-configuration interface GigabitEthernet0/0/1`)}
      <h4>Cisco IOS / IOS XE</h4>
      ${C('Cisco IOS / IOS XE', `
show vlan brief
show vlan id 100
show interfaces trunk
show running-config interface GigabitEthernet0/0/1`)}
      <h4>Raisecom</h4>
      ${C('Raisecom', `
show mac-address-table l2-address vlan 2502`)}
      <h4>Интерпретация</h4>
      ${T(['Наблюдение', 'Возможный вывод', 'Следующее действие'], [
        ['Порт не входит в нужный VLAN', 'Трафик может не проходить', 'Проверить конфигурацию порта и VLAN'],
        ['VLAN есть, но MAC отсутствует', 'Клиент не отправляет трафик или есть проблема L2', 'Проверить линк, порт и удалённое устройство'],
        ['MAC есть в другом VLAN', 'Возможна ошибка конфигурации VLAN', 'Проверить принадлежность порта и VLAN'],
        ['VLAN корректен, но трафик не проходит', 'Проверять маршрутизацию, ACL, MTU и сервис', 'Перейти к L3-диагностике']
      ])}
    `],
    ['MAC-таблица', `
      <h4>Huawei VRP</h4>
      ${C('Huawei VRP', `
display mac-address
display mac-address GigabitEthernet0/0/1
display mac-address vlan 3457
display mac-address vlan 3457 include 00:11:22:33:44:55`)}
      <h4>Cisco IOS / IOS XE</h4>
      ${C('Cisco IOS / IOS XE', `
show mac address-table
show mac address-table interface GigabitEthernet0/0/1
show mac address-table vlan 100`)}
      <h4>Raisecom</h4>
      ${C('Raisecom', `
show mac-address-table l2-address port 10
show mac-address-table l2-address vlan 2502`)}
      <h4>SNR</h4>
      ${C('SNR', `
show mac-address-table interface ethernet 1/0/3`)}
      <h4>Eltex LTP-4X</h4>
      ${C('Eltex LTP-4X', `
show interfaces mac-address front-port 0`)}
      ${N('info', 'Как использовать', '<p>MAC-таблица показывает, через какой порт устройство доступно на канальном уровне. Если MAC отсутствует, проверьте, генерирует ли устройство трафик, корректен ли VLAN и не заблокирован ли порт.</p>')}
    `],
    ['Bridge', `
      <h4>MikroTik RouterOS</h4>
      ${C('MikroTik RouterOS', `
/interface bridge print
/interface bridge port print
/interface bridge vlan print
/interface bridge host print`)}
      <h4>Что проверить</h4>
      ${UL([
        'Существует ли нужный Bridge.',
        'Входит ли порт в Bridge.',
        'Какие VLAN настроены на Bridge.',
        'Есть ли MAC-адрес в Bridge.',
        'Через какой порт доступен MAC.',
        'Не заблокирован ли порт.'
      ])}
      ${N('note', 'Bridge и VLAN', '<p>Bridge объединяет интерфейсы в один домен пересылки. VLAN разделяет трафик внутри этого домена. При диагностике проверяйте и Bridge, и VLAN: порт может входить в Bridge, но не иметь нужного VLAN.</p>')}
    `],
    ['Ошибки интерфейсов', `
      <h4>Huawei VRP</h4>
      ${C('Huawei VRP', `
display interface GigabitEthernet0/0/1
display interface GigabitEthernet0/0/1 | include error|CRC|drop|discard`)}
      <h4>Cisco IOS / IOS XE</h4>
      ${C('Cisco IOS / IOS XE', `
show interfaces GigabitEthernet0/0/1
show interfaces counters errors`)}
      <h4>Raisecom</h4>
      ${C('Raisecom', `
show interface port 9
show interface port 10`)}
      <h4>Типы счётчиков</h4>
      ${T(['Счётчик', 'Что может означать', 'Что проверить'], [
        ['CRC', 'Повреждение кадра', 'Кабель, разъёмы, оптику, трансивер, длину линии'],
        ['Input errors', 'Ошибки при приёме', 'Физический уровень, кабель, трансивер, перегрузку'],
        ['Output errors', 'Ошибки при передаче', 'Перегрузку, дуплекс, кабель, трансивер'],
        ['Drops', 'Отброшенные пакеты', 'Перегрузку, policy, ACL, буферы, качество линии'],
        ['Discards', 'Отброшенные кадры или пакеты', 'Перегрузку, policy, ACL, буферы, качество линии']
      ])}
      ${N('crit', 'Важно', '<p>Рост ошибок указывает на участок, который нужно проверить, но не доказывает конкретную причину. Сопоставляйте счётчики с состоянием интерфейса, оптикой, VLAN, MAC-таблицей и временем возникновения проблемы.</p>')}
    `],
    ['Сценарий: интерфейс up, но трафика нет', `
      <h4>Алгоритм</h4>
      ${OL([
        'Проверьте состояние интерфейса, скорость и duplex.',
        'Проверьте VLAN или bridge-domain.',
        'Проверьте MAC-таблицу.',
        'Проверьте ARP.',
        'Проверьте IP-адресацию и VRF.',
        'Проверьте маршрут и обратный маршрут.',
        'Проверьте ACL, policy, NAT и MTU.',
        'Выполните ping с указанием source и VRF.',
        'Проверьте ошибки, drops и discards.'
      ])}
      ${N('info', 'Результат', '<p>Если MAC и ARP есть, а ping не проходит, проблема вероятнее в L3, маршрутизации, ACL, NAT или MTU. Если MAC и ARP отсутствуют, начинайте с L2: линка, VLAN, Bridge и состояния порта.</p>')}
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
   - `access-equipment`;
   - `l2-diagnostics`.
5. Проверьте, что GPON и FTTB по-прежнему открываются.

Следующий большой модуль — **«Возможные проблемы: 15 типовых сценариев»** (`common-problems`). В нём будут пошаговые алгоритмы для отсутствия ARP, MAC, маршрута, BGP, проблем MTU, LTE, Bridge и стороннего оператора. После него добавим **«Обозначения услуг»** (`service-codes`). [ppl-ai-file-upload.s3.amazonaws](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/2176523595/9dc47da9-dea1-42f2-a28f-0d9870e624b0/poleznye_komandy_s_vendorami.xlsx?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Checksum-Mode=ENABLED&X-Amz-Credential=ASIA2F3EMEYE4BNHHE2H%2F20261201%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20261201T074723Z&X-Amz-Expires=3424&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGgaCXVzLWVhc3QtMSJHMEUCID9j1svyOy%2FLhZ%2FvMsxoyj23pSl0jaIgKQ2Vu%2FIkzScKAiEA3Hc%2FtC8RcndPUynGpVcYVhAdPa9A%2BPjAw%2FqxuZdSSpMqgAUIMBABGgw2OTk3NTMzMDk3MDUiDA%2BNVD17ORe%2BT5w%2FDyrdBOrGxXC4zJndT0uZNm01fxa9lQNpr3%2Fuad%2BXYflwUhlsPN75D1%2B74QoGooYr7WChjGx6PxVzcyb1%2BXRkK5V50TZb1zq%2B5srtmQTZzNZZ0kLna%2B2K5aFqzJqYrSOFRixiWeHthYtpil%2FOseXoL2602tI5CHc8OzwdBVzQOwoXuuYqFlJj2vTfw2zZ6UB1htl%2Fj%2BwLdHNPbIM0%2F60EC%2BD37bYJrwPbsr02aFABv3WLtYwe3UQXqEPAgZFQxw2wTwyYDBXPNcThy%2FL%2BQmRxj3%2BGB8mJbTI1MAN3lAzNZLzxN%2BAPbbbzT8JTVtw6IempTVQJETj648PkQtAbzBn0sD3WuZUpb8A%2FCMekHAuCNKx6R%2Fi%2B%2BgxxhELhzfECzy8RXQGZ8KIxZmOnpmYkm8q4UVAGGiuGCwfQC2VLskA4gFKpO3FXdhQLTiuKibCKW8ro167KiN6ToDRdaUJ%2FIwivHyJ4yKzuhb4smTvG6uiJGd6bT80Dy%2BrCTpBDcDWumr9i%2BCyB08ZC5t5Xt4LbWjFAXkPzCKHAdOKwwviTuS%2FqaPTYRSW7nWdCjNRcz63VvQVOOiN66dW%2BfPDBarZ8Guaz9Af4a0Gu7u%2FLe%2FQX8liWh9u5Ca14RkX%2B%2FhslRSs%2Bb6WXqJhEgqQvAFzeBQj%2Fe2xLS%2FPtHGVBs%2By%2FisPuy%2F%2FWBC3p3h1JvkHd0KJ4l6tIendkdRM2A4fy1BC5YjDbfdTkwBkt1JMZL6jM5FNw95LJ3toIvrfdbEyww2qYGk3f4SwmfI4PLtTgbX1%2FQ%2FyoXLfWZDiz5%2Fz2sT7O9itBRn0T2O8VMJj2udgGOpgB62IplGV3zcrW2c3JNxifmk0axEkxo%2Fn8dATY9gG1LmPEWJ5%2FxiZbSGGJalCXWSgXOeB9A4PWQfa2QO%2FbEFfYHoBQbs7M1xdrtx%2BIT5VZv3qzfsP5lBbhxL5SCImQaRMJp4lhUDHS30VScAw9%2F6o14jAj5kSWPrv8dN%2FhJD7Uv3bTif80BXdFr1HCxFk2LGmhCgvylqX2vOk%3D&X-Amz-SignedHeaders=host&x-id=GetObject&X-Amz-Signature=d3b0b29175f221f2b00bd52ededd28ed3ef1537e96edc5e8d7d53aadf6ce5dd6)
