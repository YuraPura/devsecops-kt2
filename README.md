# Docker через Ansible

Плейбук устанавливает Docker на чистую Ubuntu 24.04 и запускает четыре контейнера Ubuntu с командой `sleep 1d`.

В hosts.ini укажи адрес сервера и имя пользователя с доступом по SSH и sudo. На машине с Ansible выполни

```sh
ansible-galaxy collection install community.docker
ansible-playbook -i hosts.ini playbook.yml -K
```

Если sudo работает без пароля, убери `-K`. Количество контейнеров, префикс имени, образ и команду можно поменять в начале playbook.yml.

Проверка на сервере

```sh
sudo docker ps -a
```

В списке должны появиться docker1, docker2, docker3 и docker4. Через сутки они остановятся.

В GitHub Actions Docker уже установлен. Там проверяется синтаксис всего плейбука и запуск четырёх контейнеров.
