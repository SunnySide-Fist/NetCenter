# NetCenter
Справочник




Следующая тема — **MikroTik RouterOS** (`mikrotik-basics`). Вставляйте её **сразу после закрывающего `});` темы `mpls-channel`**. В вашей рабочей таблице уже встречаются `autotelnet` и `PPPtelnet ... vrf ...`, но точные внутренние параметры и порядок подключения оставляю с пометкой «Требует подтверждения», чтобы не выдумывать корпоративные процедуры. 

## Куда вставить

Найдите:

```javascript
id: 'mpls-channel',
```

Прокрутите до конца объекта:

```javascript
  ]
});
```

Сразу после этой строки вставьте блок ниже.

## Модуль: MikroTik RouterOS

```javascript
D({
  id: 'mikrotik-basics',
  s: 'mpls',
  title: 'MikroTik RouterOS: базовая диагностика',
  sum: 'Подключение, интерфейсы, ARP, MAC-таблица, Bridge, маршрутизация, ping и диагностика LTE.',
  kw: ['MikroTik', 'RouterOS', 'интерфейсы', 'ARP', 'MAC', 'Bridge', 'bridge port', 'VLAN', 'маршрутизация', 'ping', 'LTE', 'RSRP', 'RSRQ', 'SINR', 'модем'],
  ch: [
    ['Подключение', `
      <h4>Способы доступа</h4>
      ${UL([
        'Подключение через корпоративный механизм автоматического доступа.',
        'Подключение по Telnet или SSH, если это разрешено политикой компании.',
        'Подключение через Winbox, если это предусмотрено рабочим процессом.'
      ])}
      ${N('warn', 'Требует подтверждения', '<p>Параметры AutoTelnet, использование asr_ppp, адреса управления, VRF управления, логины и порядок подключения должны быть подтверждены внутренней документацией компании. В модуле они не выдумываются.</p>')}
      <h4>Что проверить после входа</h4>
      ${OL([
        'Версию RouterOS.',
        'Список интерфейсов.',
        'Состояние нужного интерфейса.',
        'IP-адреса.',
        'ARP и MAC-таблицу.',
        'Bridge и его порты.',
        'Таблицу маршрутизации.'
      ])}
      <h4>Версия RouterOS</h4>
      ${C('MikroTik RouterOS', `
/system resource print`)}
      <p>Версия RouterOS важна: синтаксис и доступные параметры могут отличаться между версиями.</p>
    `],
    ['Интерфейсы', `
      <h4>Просмотр интерфейсов</h4>
      ${C('MikroTik RouterOS', `
/interface print
/interface print detail
/interface monitor-traffic`)}
      <h4>Состояние интерфейса</h4>
      ${C('MikroTik RouterOS', `
/interface print detail where name=ether1
/interface ethernet monitor ether1 once`)}
      <h4>IP-адреса и MAC</h4>
      ${C('MikroTik RouterOS', `
/ip address print
/interface print detail where name=ether1`)}
      <h4>Ошибки и счётчики</h4>
      ${C('MikroTik RouterOS', `
/interface print stats-detail
/interface print stats-detail where name=ether1`)}
      ${N('info', 'Интерпретация', '<p>Проверяйте состояние интерфейса, скорость, duplex, ошибки, drops и discards. Рост ошибок указывает на участок, который нужно проверить отдельно, но не доказывает конкретную причину неисправности.</p>')}
    `],
    ['ARP и MAC', `
      <h4>Просмотр ARP</h4>
      ${C('MikroTik RouterOS', `
/ip arp print
/ip arp print where address=198.51.100.10`)}
      <h4>Просмотр MAC-таблицы</h4>
      ${C('MikroTik RouterOS', `
/interface bridge host print
/interface bridge host print where mac-address=00:11:22:33:44:55`)}
      <h4>Поиск интерфейса по MAC</h4>
      ${C('MikroTik RouterOS', `
/interface bridge host print where mac-address=00:11:22:33:44:55`)}
      ${N('note', 'Динамические и статические записи', '<p>Динамическая запись получена автоматически. Статическая запись задана администратором. Не делайте вывод о неисправности только по типу записи: сначала проверьте VLAN, Bridge, состояние порта и наличие трафика от устройства.</p>')}
    `],
    ['Bridge', `
      <h4>Поиск Bridge</h4>
      ${C('MikroTik RouterOS', `
/interface bridge print
/interface bridge print detail`)}
      <h4>Порты Bridge</h4>
      ${C('MikroTik RouterOS', `
/interface bridge port print
/interface bridge port print where bridge=bridge1`)}
      <h4>VLAN</h4>
      ${C('MikroTik RouterOS', `
/interface bridge vlan print
/interface bridge vlan print detail`)}
      <h4>MAC-таблица Bridge</h4>
      ${C('MikroTik RouterOS', `
/interface bridge host print
/interface bridge host print where bridge=bridge1`)}
      ${N('info', 'Порядок диагностики', '<p>Сначала найдите Bridge, затем определите, входит ли нужный порт в него. После этого проверьте VLAN, состояние порта и MAC-таблицу. Это позволяет понять, через какой интерфейс проходит трафик.</p>')}
    `],
    ['Маршрутизация и ping', `
      <h4>Таблица маршрутизации</h4>
      ${C('MikroTik RouterOS', `
/ip route print
/ip route print detail
/ip route print where dst-address=198.51.100.0/24`)}
      <h4>Ping</h4>
      ${C('MikroTik RouterOS', `
/ping 198.51.100.10
/ping 198.51.100.10 src-address=192.0.2.1`)}
      <h4>Проверка соседнего узла</h4>
      ${C('MikroTik RouterOS', `
/ping 198.51.100.1 count=5
/ping 198.51.100.1 src-address=192.0.2.1 count=5`)}
      ${N('warn', 'VRF', '<p>Проверка маршрута в отдельной VRF зависит от конкретной конфигурации RouterOS и используемой версии. Не предполагайте, что команда для одной VRF будет корректна на другом устройстве или в другой версии RouterOS.</p>')}
    `],
    ['LTE', `
      <h4>Проверка модема</h4>
      ${C('MikroTik RouterOS', `
/interface lte print
/interface lte monitor once`)}
      <h4>Показатели сигнала</h4>
      ${T(['Показатель', 'Что показывает', 'Как использовать'], [
        ['RSRP', 'Уровень опорного сигнала', 'Оценивает мощность принятого опорного сигнала'],
        ['RSRQ', 'Качество сигнала', 'Учитывает отношение сигнала к помехам и загрузку'],
        ['SINR', 'Отношение сигнала к помехам', 'Помогает оценить качество радиосреды'],
        ['RSSI', 'Общая мощность принятого сигнала', 'Менее показательна для оценки качества, чем RSRP и SINR']
      ])}
      ${N('warn', 'Пороги зависят от условий', '<p>Значения RSRP, RSRQ и SINR нельзя оценивать по одним универсальным порогам. Они зависят от модели модема, частотного диапазона, стандарта сети, загрузки соты и условий радиоэфира. Сравнивайте значения с историческими показателями конкретного подключения и результатами диагностики оператора.</p>')}
      <h4>Как отличить проблему</h4>
      ${UL([
        'Если сигнал низкий или нестабильный, проверяйте радиомодуль, антенну, расположение, помехи и качество покрытия.',
        'Если сигнал нормальный, но нет доступа, проверяйте регистрацию в сети, APN, IP-адрес, маршруты, NAT и firewall.',
        'Если ping проходит, а услуга не работает, проверяйте MTU, MSS, NAT, firewall и прикладной сервис.',
        'Если проблема возникает только при высокой загрузке, возможна перегрузка соты или ограничения оператора.'
      ])}
    `],
    ['Сценарий диагностики', `
      <h4>Проблема: нет доступа через MikroTik</h4>
      ${OL([
        'Проверьте версию RouterOS и список интерфейсов.',
        'Проверьте состояние нужного интерфейса и наличие ошибок.',
        'Проверьте IP-адреса и ARP.',
        'Проверьте Bridge, его порты и VLAN.',
        'Проверьте MAC-таблицу Bridge.',
        'Проверьте маршрут до удалённой сети.',
        'Выполните ping с указанием source-адреса.',
        'Если используется LTE, проверьте модем, регистрацию и показатели сигнала.',
        'Если ping проходит, а услуга нет, проверьте MTU, MSS, NAT, firewall и прикладной сервис.'
      ])}
      ${N('info', 'Результат', '<p>После каждого шага фиксируйте команду, вывод и вывод. Это позволяет определить, на каком участке возникла проблема: клиент, MikroTik, Bridge/VLAN, маршрутизация, LTE или транспортная сеть.</p>')}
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
   - `mikrotik-basics`.
5. Проверьте, что GPON и FTTB по-прежнему открываются.

Следующий модуль — **Raisecom**: интерфейсы, VLAN, MAC-таблица, логи, версия ПО и диагностика сервисных портов. В вашей таблице уже есть команды `show interface port`, `show mac-address-table l2-address`, `show logging file` и `show version risecom` — они будут основой для следующего модуля. [ppl-ai-file-upload.s3.amazonaws](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/2176523595/9dc47da9-dea1-42f2-a28f-0d9870e624b0/poleznye_komandy_s_vendorami.xlsx?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Checksum-Mode=ENABLED&X-Amz-Credential=ASIA2F3EMEYE36NOWPQ5%2F20261130%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20261130T113516Z&X-Amz-Expires=2323&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFQaCXVzLWVhc3QtMSJHMEUCIDw4Gl10pjhXbfb3aXYaiDGxIyZ7UF5K5wZz7nnWLnckAiEA3wSc6JP43AsgeLJMDzUsK4fMUDMny9J%2FrDH9nnw3YDAqgAUIGxABGgw2OTk3NTMzMDk3MDUiDFJxglFCpmBYPYS39yrdBC4qkbHp8iWX3Qt2VzBbyXuTtsvcZx6R75jNJjq0kpBZf5fMa2vR%2Fxm2sSM%2BYJpbmY0zwGX2M4xf%2BZwMaxvOhNXG%2BDIQGN9Lw%2BCMuW5iAJCusTBRwxW7yYJ7adNJXNksDMEgm31tWz%2Bg5psZfQSplPEEOiCI3iYX%2BAatBXGccip%2BU4i9FmXD4GO1I3eJlCQSFIhoqD60N34tWiLTHvuShwAz6CIrG5%2Fe9CZrDJbC4040HmjJB1VI1lWlhEgon9vWvVUAisLfgxCYNxGVEHM2PAd2PivwXfHZJGZDJ5SfUgU4DYSnJvDkfYv%2F2RIvPgGKm%2FTGuDkCfWTqBwiJ81PI046UkXUEqw%2BVGhR%2FOE8CA8nqRnmDDi7RwiYEMtElPcXUgCXgF45esCvxlbkvGKzsgTIB4RFYa8%2B77vnH%2BRbBlA36swcvrp%2BaWoavhs8Loycysu%2BqeYNXBtRxC94fOVKZE5RvivFZtQjW0ZL3n9bk3fJfLdukvStNwj3mx9ZHQ5BVbblP1qZNJYNofRIhPWEyHEZxKmkl%2BYwShizgJ17fSV%2Bvnv2T%2BkbH1YtfIezonWsnESY8kIpHNfX6%2F7r0FVlTya5r33IuEPTUWrarPBthZJoznfX1T4JILu4xNAZY0IBEfnaE1L7wMstLj1tvaxu%2FjVziJHqRjM0U1SkReRplDxY%2BVly%2FV4YEcH4HMTd4ra6LOJr7RaNoLca%2BGRyH6VHYTvAbiCqRHhsKo1uDa8GtuRF9o8nsjA0BhOHf6v3X%2BZAv3dQkyIAep6PYwBI%2FltwpHtwG2irw2IqTUkD26FbHMLS1tdgGOpgBOGvoae4FSGCpPtHsBRZZ1oxEEbZt5wOvD3KAFMRjuI6J9hy%2FyS6Kn0NzSYD3T6m5OJg3BHctqplBpguKzD8EFaf3qWwoSINNoG186%2Fm%2BMkzsQhXzRVKG%2BwmHR%2Fw05dhy3VFoAif4WzpqW2%2BFDdaForaFT%2B8v5dOfiVX5LSGhbFyfawH9vlvsMrU1NN8oljVhCwzuTWurasI%3D&X-Amz-SignedHeaders=host&x-id=GetObject&X-Amz-Signature=445c6cc8159a61dd593e4ae0acdace3fcab3d6015c897b9d304a7a2005d8672e)
