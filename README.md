Следующая тема — **Cisco ASR** (`cisco-asr-basics`). Вставляйте её **сразу после закрывающего `});` темы `raisecom-basics`**. В рабочей таблице подтверждены `autotelnet asrnat`, `show ip access ... include ...` и `PPPtelnet ... vrf ...`; внутренние параметры подключения оставляю с пометкой «Требует подтверждения». 

## Куда вставить

Найдите:

```javascript
id: 'raisecom-basics',
```

Прокрутите до конца объекта:

```javascript
  ]
});
```

Сразу после этой строки вставьте блок ниже.

## Модуль: Cisco ASR

```javascript
D({
  id: 'cisco-asr-basics',
  s: 'mpls',
  title: 'Cisco ASR: базовая диагностика',
  sum: 'Разделение IOS XR и IOS XE, проверка интерфейсов, ACL, VRF, маршрутов, BGP и доступности.',
  kw: ['Cisco ASR', 'ASR 9000', 'ASR 1000', 'IOS XR', 'IOS XE', 'autotelnet', 'PPPtelnet', 'VRF', 'ACL', 'access-list', 'show ip access', 'BGP', 'маршрутизация', 'диагностика ASR'],
  ch: [
    ['Определите платформу', `
      <h4>Почему это важно</h4>
      <p>Cisco ASR — семейство оборудования, а не одна операционная система. Перед диагностикой определите платформу и версию ПО: синтаксис IOS XR и IOS XE существенно различается.</p>
      ${T(['Семейство', 'Типовая ОС', 'Особенность'], [
        ['ASR 9000', 'IOS XR', 'Модульная операционная система, используется в операторских платформах'],
        ['ASR 1000', 'IOS XE', 'Маршрутизаторы серии ASR 1000 с IOS XE'],
        ['Другие модели ASR', 'Зависит от модели', 'Проверяйте модель и версию ПО перед выполнением команд']
      ])}
      ${N('warn', 'Не смешивайте команды', '<p>Команды IOS XR и IOS XE нельзя смешивать в одном примере. Команда, работающая на одной платформе, может отсутствовать или иметь другой синтаксис на другой.</p>')}
      <h4>Подключение</h4>
      ${UL([
        'Подключайтесь через утверждённый корпоративный механизм.',
        'Проверьте адрес управления, VRF управления и права доступа.',
        'После входа определите платформу и версию ПО.',
        'Соберите исходное состояние интерфейсов, ACL, маршрутов и BGP до изменений.'
      ])}
      ${N('note', 'Требует подтверждения', '<p>Параметры AutoTelnet, использование PPPtelnet, адреса систем управления, VRF управления, логины и порядок подключения должны быть подтверждены внутренней документацией компании.</p>')}
    `],
    ['Интерфейсы и ACL', `
      <h4>Проверка ACL</h4>
      <p>В рабочем примере используется команда просмотра ACL с фильтрацией по IP-адресу. Она позволяет найти правила, относящиеся к конкретному адресу, и увидеть счётчик совпадений.</p>
      ${C('Cisco ASR', `
show ip access serviceok include X.X.X.X`)}
      ${N('info', 'Как читать результат', '<p>В выводе проверяйте: имя ACL, правило permit или deny, адрес источника или назначения, счётчик matches. Наличие правила не означает, что трафик проходит: нужно учитывать порядок правил и направление применения ACL.</p>')}
      <h4>Проверка интерфейсов</h4>
      ${C('Cisco IOS XR', `
show interfaces
show interfaces description
show ipv4 interface brief`)}
      ${C('Cisco IOS XE', `
show interfaces
show ip interface brief
show interfaces description`)}
      ${N('warn', 'Проверьте версию', '<p>Состав команд и вывод зависят от версии IOS XR или IOS XE. Перед использованием команды на конкретном ASR сверьте её с документацией соответствующей версии ПО.</p>')}
    `],
    ['VRF и маршрутизация', `
      <h4>Проверка VRF</h4>
      ${C('Cisco IOS XR', `
show vrf
show route vrf CUSTOMER-A
show bgp vrf CUSTOMER-A`)}
      ${C('Cisco IOS XE', `
show vrf
show ip route vrf CUSTOMER-A
show bgp vpnv4 unicast vrf CUSTOMER-A`)}
      <h4>Проверка доступности</h4>
      ${C('Cisco IOS XR', `
ping vrf CUSTOMER-A 198.51.100.10
traceroute vrf CUSTOMER-A 198.51.100.10`)}
      ${C('Cisco IOS XE', `
ping vrf CUSTOMER-A 198.51.100.10
traceroute vrf CUSTOMER-A 198.51.100.10`)}
      ${N('info', 'Порядок диагностики', '<p>Сначала определите VRF, затем проверьте интерфейс, маршрут, обратный маршрут, ACL и BGP. Наличие маршрута не гарантирует прохождение трафика.</p>')}
    `],
    ['BGP', `
      <h4>Проверка BGP</h4>
      ${C('Cisco IOS XR', `
show bgp summary
show bgp vpnv4 unicast summary
show bgp vpnv4 unicast vrf CUSTOMER-A`)}
      ${C('Cisco IOS XE', `
show bgp ipv4 unicast summary
show bgp vpnv4 unicast all summary
show bgp vpnv4 unicast vrf CUSTOMER-A`)}
      ${N('warn', 'Если соседство Established, но маршрута нет', '<p>Проверьте address-family, RD, route-target import/export, route-map, фильтрацию префиксов, наличие маршрута в BGP table и наличие VPN-метки. Отсутствие одного префикса не доказывает неисправность BGP.</p>')}
    `],
    ['Сценарий диагностики', `
      <h4>Проблема: трафик не проходит через Cisco ASR</h4>
      ${OL([
        'Определите платформу и версию ПО.',
        'Проверьте состояние интерфейса.',
        'Проверьте VRF и IP-адресацию.',
        'Проверьте ACL и счётчики совпадений.',
        'Проверьте маршрут и обратный маршрут.',
        'Проверьте BGP-соседство и наличие маршрута.',
        'Выполните ping и traceroute в нужной VRF.',
        'Если ping проходит, а услуга нет, проверьте MTU, MSS, NAT, firewall и прикладной сервис.'
      ])}
      ${N('info', 'Результат', '<p>После каждого шага фиксируйте команду, вывод и вывод. Это позволяет определить, на каком участке возникла проблема: клиент, Cisco ASR, ACL, VRF, BGP, маршрутизация или транспортная сеть.</p>')}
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
   - `cisco-asr-basics`.
5. Проверьте, что GPON и FTTB по-прежнему открываются.

Следующий модуль — **Eltex**. В рабочей таблице уже есть фрагмент по `ELTEX LTP-4X`, `ONT`, `show interface ont`, MAC-таблице и VLAN; для корректного раздела важно будет разделить **OLT/ONT** и **коммутаторы/маршрутизаторы Eltex**, поскольку это разные классы оборудования. [ppl-ai-file-upload.s3.amazonaws](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/2176523595/9dc47da9-dea1-42f2-a28f-0d9870e624b0/poleznye_komandy_s_vendorami.xlsx?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Checksum-Mode=ENABLED&X-Amz-Credential=ASIA2F3EMEYETOCWMALW%2F20261130%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20261130T123122Z&X-Amz-Expires=2034&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFUaCXVzLWVhc3QtMSJGMEQCIDw89NBhBqfOLXu2RcqT9KJ7Zq796k%2BHTDIMNXA%2BU6RrAiAYpm6TiC8H8knzvfLaeYQSSqA5wj%2BvBYwI24QfvLOAQSqABQgdEAEaDDY5OTc1MzMwOTcwNSIMTZKD%2F03bkIz%2Fp5vUKt0EKg1cLt6FKm1C4H0K3d1ansYe3I1bPP1%2B44BApZnLKZ4zt%2BHChxb7gDocoBABay5DkaXiQY%2BsWJdFPRXevJU5u4rsMJ1xD0b1EUTDSmBq4O5S%2FWTg%2B%2FA6YTn0Sh542%2BLww1lUzqA0%2FpixLTvuHLZ3QBYDK4EGAnc%2FKO%2FYVuOwl9A5H2c%2FNKMpzLP8sACGSI%2F0qH07kxRUM5OTBWqY1%2BIIFhLoSaCf8DVNCfxGU7UhXHrUiLlKDeXQycT%2FG%2BpUWsbjguvdzqG6P9%2B8oB1x8zd%2BQ9vLRsVOQJ59%2FYhUkpHCnNn6LKv7jAwHhSkLmWmdNkrJvFMRjUbbQohREP4lIdsLryd30%2FszprU1JJahaPjkH89CB2MZ83K135nSxlJ5oMeZRRItEXxLmBNHN7otRHCwu%2BWdil0rd4YI4J4j9wxUh2MudpzqW5xcjnWNbR3XUzFUZte0sP%2FOEbt%2FL9vOFhiCpbtbnqokYkkcOQcQXrlcGL5YrwmEncSo%2BGLs%2FUwysNuY3UqGJmosUqQ6nXEGbVejhnC0Uog5iDDlvb5avk99Nv569bgoHqV1vqEvrTvfvkOYV1zOtpDgV%2FMFNf0KrX4rzjp3AIALyHAGjA17xvY5sV47Qxi0UV3wsjJ4Xg9dFe8JDEfoJuVsdpGa%2B%2FDppvCkemGw%2BfZrf%2BC7wtB39hA36xaPPWDw1SYgPdb7Is1YG8CPb9wmaZttSbJ91FWRjPZJhGt2AHKpB1fWCGkCGyp%2F%2B9zeIGP7oWgqodT5xrnTA0wYLW8EJJH0cKGPbsI1RqyXRpnatxUXaAfvqFJfzgAwuc212AY6mQHF%2FWoCaHq197oIpm3V9CneMEr9j%2FnJ%2B7kfF6NHs%2BGXG%2BFsrgKKfDWHHPThzW72AHCFBcj4CaHC9xhAwOOgtItXZKcs182TuzYDXX148upXpyasYqlsXOkOZHZ1HBNMjGRSkM4ywFKp%2BFLnooxsDz4A8lsqxITru6U1Bl0mU6MXYAMgw%2FevB1QUoQ2jj3VOIw4l7W88kR8n4wA%3D&X-Amz-SignedHeaders=host&x-id=GetObject&X-Amz-Signature=cba36650ec650e2ccafda83bdeaa73ba4a5070977e8bd275d4e4fd64052ac634)
