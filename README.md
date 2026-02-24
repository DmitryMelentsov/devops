### Задание 1
```bash
awk '{sum[$1]+=$10} END{for(ip in sum) print sum[ip] " bytes for " ip}' access.log
```

### Задание 2
```bash
lsof -i TCP | grep ESTABLISHED
```

### Задание 3
База перестала обрабатывать запросы, потому что все доступные треды MySQL были заняты долгими или зависшими запросами.

В результате сервер достиг лимита по соединениям, thread cache опустел до нуля, и все активные соединения оказались заняты

Даже существующие соединения не могли выполнять новые запросы, так как соответствующие треды были заняты.
Из-за этого график Questions упал до нуля

Приложение было недоступно **~20 минут** на момент скриншота (с 13:01 база перестала отвечать)

### Задание 4
1) ```FROM ubuntu:latest``` Я бы сказал, что лучше не использовать `latest`, так как он может внезапно обновиться и сломать сборку. Лучше указать конкретную версию
2) ```MAINTAINER MyCompany``` Устаревшая директива, лучше использовать LABEL
3) ```COPY . /var/www/html``` Копирует всё, включая ненужные файлы. Лучше указать конкретные файлы/директории. Так же я бы перенес эту команду ниже, чтобы при обновлении приложения не портился кэш установки
4) ```RUN apt-get update -y``` и ```RUN apt-get install -y nginx``` лучше объединить в один слой, чтобы уменьшить размер образа, так же следует очищать кэш apt после установки, разделять эти команды на две - серьезная ошибка, так же еще потому что между слоями не сохраняется кэш и списки из ```apt-get update``` не видны в следующем RUN

#### Исправленный Dockerfile
```Dockerfile
FROM ubuntu:22.04

LABEL maintainer="MyCompany"

RUN apt-get update && \
    apt-get install -y nginx && \
    rm -rf /var/lib/apt/lists/*

COPY . /var/www/html

CMD ["nginx", "-g", "daemon off;"]
```
#### Либо можно еще лучше:
```Dockerfile
FROM nginx:stable-alpine

LABEL maintainer="MyCompany"

COPY . /usr/share/nginx/html
```

### Задание 5
Если есть возможность - сразу же отключу проблемный узел от балансировщика, если это невозможно - откачу версию приложения/конфигурации. Подключусь к узлу напрямую, попробую следующие команды:
- ```top```, ```free -m```, ```df -h```, ```iostat```, ```vmstat``` - чтобы понять, в чем может быть проблема (нагрузка на CPU, память, диск и т.д.)
- ```systemctl restart nginx``` - если не помогло, можно попробовать убить nginx через ```killall -9 nginx``` и запустить его снова, но это надо делать аккуратно и осознанно (если не потеряются никакие важные данные)
- Проверить конфиг nginx на наличие ошибок через ```nginx -t```
- Проверить логи ```tail -f /var/log/nginx/error.log```
- ```journalctl -u nginx --since "5 minutes ago"```
- ```tail -f /var/log/syslog | grep nginx```
- Можно так же проверить какие порты слушает nginx через ```ss -tulnp | grep nginx```
- Важно посмотреть правила файрвола, возможно он блокирует трафик на нужные порты через ```iptables -L -n```

### Задание 6
#### Шаги развертывания:
1) Подготовить кластер Kubernetes (например с помощью Minikube)
2) Создать Deployment
3) Установить Ingress Controller (например Nginx Ingress)
4) Настроить сервис и Ingress для доступа к приложению
5) Все это применить и протестировать
#### Манифесты
- Deployment:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  labels:
    app: my-app
spec:
  replicas: 3 # количество реплик
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: image:tag # нужно указать имя образа
        ports:
        - containerPort: 80
        # (нужно для перезапуска контейнера при проблемах)
        livenessProbe:
          httpGet:
            path: /health
            port: 80
          initialDelaySeconds: 15 
          periodSeconds: 20
        # (нужно для исключения контейнера из балансировки при проблемах)
        readinessProbe:  
          httpGet:
            path: /health
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 10
```
- Service:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app
spec:
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
  type: ClusterIP
```
- Ingress:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
    - host: hostname # нужно указать имя хоста (можно вообще убрать)
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: my-app
                port:
                  number: 80
```

### Задание 7

- Ответить заказчику, чтобы он не волновался, и что я уже занимаюсь проблемой
- В зависимости от важности проекта и других факторов сообщу начальству об инциденте
- В случае, если начальство не отвечает или делегировало решение проблемы мне, начну с уточнения деталей у заказчика (были ли уже подобные случаи, как долго приложение недоступно, были ли предпосылки)
- Параллельно проверю мониторинг и логи, попробую воспроизвести проблему
- Перезапущу сервис, если это точно не повредит данным
- Посмотрю на последние изменения в коде, конфигурации, инфраструктуре
- Если не получается быстро решить проблему откачусь на предыдущую стабильную версию, предупредив начальсво и заказчика о возможной потере данных
- После решения проблемы отпишусь заказчику и начальству
