# ДЗ 4. Облака

**Венгеров Виталий Романович**

Ожидаемая оценка — 6 баллов.
Бонус за Terraform — 0 баллов.

## 1. Облачная сеть

Создал виртуальную сеть hw4-network и подсеть hw4-d с диапазоном адресов 10.77.3.0/24.

![Консоль Yandex Cloud после входа. Сеть hw4-network и три активные подсети](screenshots/network.jpg)

## 2. Подсеть для виртуальной машины

Для виртуальной машины выбрал подсеть `hw4-d` в зоне `ru-central1-d`. Её диапазон IPv4 — `10.77.3.0/24`.

![Подсеть hw4-d в сети hw4-network с диапазоном 10.77.3.0/24](screenshots/subnet.jpg)

## 3. Виртуальная машина

Создал виртуальную машину check с Ubuntu 24.04 LTS
и подключил её к подсети hw4-d.

- Диапазон подсети — 10.77.3.0/24
- Внутренний IP — 10.77.3.21
- Внешний IP — 153.51.185.79

![Сетевой интерфейс ВМ check, подсеть hw4-d и оба IPv4-адреса](screenshots/vm.jpg)

## 4. Проверка по SSH

Подключился по SSH, используя ключ пользователя `student`.

```bash
ssh -i ~/.ssh/hw4_key student@153.51.185.79
```

На виртуальной машине выполнил две команды.

```console
student@check:~$ hostname
check
student@check:~$ ip -brief address
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             10.77.3.21/24 metric 100 fe80::d20d:7cff:fe34:7c4a/64
```

![SSH-сеанс student@check и вывод команд hostname и ip -brief address](screenshots/ssh.jpg)
