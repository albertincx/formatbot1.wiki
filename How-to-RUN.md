Welcome to the formatbot1 wiki!
## Installation

1. clone the repo

```
git clone  https://github.com/albertincx/formatbot1.git
cd formatbot1
```

2. install modules and dev module

```
yarn
bash dev-install.txt
```
3. Create bot by https://t.me/BotFather and set TBTKN to .env file (**REQUIRED**)

```
TBTKN=you bot token from BotFather
TGADMIN=you telegram ID
```
4. Get the multiple tokens from http://telegra.ph/api  and set to .env file (**REQUIRED**)

```
TGPHTOKEN_0=telegra.ph token 
TGPHTOKEN_1=telegra.ph token 
...
TGPHTOKEN_6=telegra.ph token 
```
5. Go to https://cloudamqp.com/ and get the URI, set MESSAGE_QUEUE to .env file (**REQUIRED**)

```
MESSAGE_QUEUE=uri from cloudamqp
```
6. run

```
yarn dev or PORT=CUSTOM_PORT yarn dev
```