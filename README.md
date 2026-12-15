# TP29 — RabbitMQ Management avec Docker

Ce projet reproduit le [TP29 du cours Architecture Microservices](https://mliaedu.toubkalit.com/student/courses/7/labs/279) : démarrer RabbitMQ Management, créer un échange direct durable `2iteExchange`, une file classique durable `2iteQueue`, les lier avec une clé de routage vide, puis publier et lire un message.

## Démarrer

Docker Desktop doit être lancé. Depuis ce dossier :

```powershell
docker compose up -d
docker compose ps
```

L'image est `rabbitmq:3.12.9-management`. Le conteneur s'appelle `rabbit-server`, avec l'hôte interne `rabbit`. L'interface est sur <http://127.0.0.1:15672> et AMQP sur `127.0.0.1:5672`. Les ports sont accessibles uniquement depuis la machine locale. Le volume `rabbitmq_data` garde les données entre redémarrages. Pour arrêter sans supprimer le volume :

```powershell
docker compose down
```

La commande du TP en mode `docker run` est équivalente :

```powershell
docker pull rabbitmq:3.12.9-management
docker run -d --hostname rabbit --name rabbit-server -p 127.0.0.1:15672:15672 -p 127.0.0.1:5672:5672 rabbitmq:3.12.9-management
```

Utiliser soit Compose, soit `docker run`, car les deux commandes réservent le même nom de conteneur et les mêmes ports.

## Manipulation dans l'interface

1. Ouvrir <http://127.0.0.1:15672> et se connecter avec `guest` / `guest` depuis la machine locale.
2. Dans **Exchanges**, ajouter `2iteExchange` avec le type **direct** et **Durable** activé. Ouvrir sa page et vérifier `type: direct`, `durable: true`.
3. Dans **Queues and Streams**, ajouter `2iteQueue`, type **Classic**, **Durable** activé.
4. Dans la page de `2iteExchange`, ajouter un binding **To queue** vers `2iteQueue`, avec **Routing key** vide.
5. Dans **Publish message**, laisser **Routing key** vide, saisir `Hi I'm Oussama from RabbitMQ WebUI`, puis cliquer **Publish message**.
6. Dans `2iteQueue`, vérifier **Ready > 0**. Sous **Get messages**, choisir **Nack message requeue true**, encodage **Auto string / base64**, **Messages: 1**, puis cliquer **Get Message(s)**. Le payload s'affiche et reste dans la file.

Un échange `direct` route le message lorsque sa clé de publication correspond exactement à celle du binding. Ici les deux clés sont vides. **Ack message** retire le message ; **Nack + requeue true** permet de le relire sans vider la file.

## Contrôle avec l'API Management

Après les manipulations, les commandes suivantes affichent l'échange, la file, le binding et les messages en attente :

```powershell
$auth = 'guest:guest'
curl.exe -u $auth http://127.0.0.1:15672/api/exchanges/%2F/2iteExchange
curl.exe -u $auth http://127.0.0.1:15672/api/queues/%2F/2iteQueue
curl.exe -u $auth http://127.0.0.1:15672/api/bindings/%2F/e/2iteExchange/q/2iteQueue
```

Le compte `guest` est réservé aux accès locaux dans cette démonstration. Pour une machine partagée ou un déploiement réseau, créer un compte dédié et adapter la configuration avant d'exposer l'interface.

## Résultat vérifié

Le 15 décembre 2026, les manipulations ont été réalisées dans RabbitMQ Management 3.12.9. L'API Management a confirmé l'échange `2iteExchange` (`direct`, durable), la file `2iteQueue` (`classic`, durable) et un binding entre les deux avec une clé de routage vide. Le message `Hi I'm Oussama from RabbitMQ WebUI` a été publié et affiché avec **Get Message(s)** en mode **Nack message requeue true**. Après cette lecture, la file contenait encore **1 message Ready**.
