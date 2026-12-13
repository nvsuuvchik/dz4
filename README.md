# ДЗ-4: Облака (Yandex Cloud)
- **ФИО:** Афанасьева Анастасия
- **Ожидаемое количество баллов:** 6 баллов
- **Ожидаемые Terraform-бонусы:** 0 баллов (инфраструктура создана через консоль управления Yandex Cloud)
## Уровень 4 балла — Регистрация и вход в консоль
1. Зарегистрирован аккаунт в Yandex Cloud и активирован стартовый грант (4 000 ₽).
2. Выполнен вход в консоль управления Yandex Cloud (`ru-central1`).
**Скриншот консоли Yandex Cloud после входа:**
![Консоль Yandex Cloud](./image.png)
## Уровень 6 баллов — Создать ВМ и сеть
1. В Yandex Virtual Private Cloud создана облачная сеть **`homework4`** (`enpfch6te23j86ga97qq`).
2. Создана подсеть **`subnetwork-86118`** (`fl8hvbtldbu3vor1e50i`) в зоне доступности `ru-central1-d`.
3. В Yandex Compute Cloud создана виртуальная машина на базе Ubuntu 26.04 LTS **`compute-vm-2-2-10-ssd-1797185715402`** (`fv4kh11r0m4qnk35hohp`, 2 vCPU, 2 ГБ RAM) и подключена к подсети `subnetwork-86118`.
4. Выполнено подключение к ВМ по SSH и проверка сетевых настроек командами `hostname` и `ip -brief address`:
```text
ubuntu@compute-vm-2-2-10-ssd-1797185715402:~$ hostname
compute-vm-2-2-10-ssd-1797185715402
ubuntu@compute-vm-2-2-10-ssd-1797185715402:~$ ip -brief address
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             10.10.0.20/24 metric 100 fe80::d20d:14ff:fe88:6bb0/64
