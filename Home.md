<img src="https://logowik.com/content/uploads/images/heroku8748.jpg" width="200">

Heroku is a cloud platform as a service (PaaS) supporting several programming languages. One of the first cloud platforms, Heroku has been in development since June 2007, when it supported only the Ruby programming language, but now supports Java, Node.js, Scala, Clojure, Python, PHP, and Go.[1][2] For this reason, Heroku is said to be a polyglot platform as it has features for a developer to build, run and scale applications in a similar manner across most languages. 

Applications that are run on Heroku typically have a unique domain used to route HTTP requests to the correct application container[15] or dyno.[16] Each of the dynos are spread across a "dyno grid" which consists of several servers. Heroku's Git server handles application repository pushes from permitted users.[17]
All Heroku services are hosted on Amazon's EC2 cloud-computing platform.[18]


***


# Heroku su gitpod

Creando una nuova istanza di Gitpod a partire da questo repository ([https://github.com/malizia-g/heroku_gitpod ](https://github.com/malizia-g/heroku_gitpod )) si crea un ambiente che permette il deploy su Heroku.

Analizziamo il contenuto del repository, sono presenti alcuni file che vanno capiti bene

* [https://github.com/malizia-g/heroku_gitpod/blob/master/.gitpod.yml](.gitpod.yml)
* [https://github.com/malizia-g/heroku_gitpod/blob/master/.gitpod.Dockerfile](.gitpod.Dockerfile)
* [https://github.com/malizia-g/heroku_gitpod/blob/master/Procfile](Procfile)
* [https://github.com/malizia-g/heroku_gitpod/blob/master/index.js](index.js)
* [https://github.com/malizia-g/heroku_gitpod/blob/master/package.json](package.json)


### Per maggiori dettagli sull’uso di Heroku
> * [https://devcenter.heroku.com/articles/preparing-a-codebase-for-heroku-deployment](https://devcenter.heroku.com/articles/preparing-a-codebase-for-heroku-deployment)
> * [https://devcenter.heroku.com/articles/git#creating-a-heroku-remote](https://devcenter.heroku.com/articles/git#creating-a-heroku-remote)

## Rispondi alle seguenti domande sulla configurazione di gitpod
1. A cosa serve il file .gitpod.yml ?
2. A cosa serve il file .gitpod.Dockerfile ? 
   - Descrivi cosa fanno il comando FROM e i comandi RUN

## ESERCIZIO
Crea un workspace clonando il repository su gitpod.
Segui le istruzioni per fare il deploy su Heroku [https://devcenter.heroku.com/articles/git#creating-a-heroku-remote](creating-a-heroku-remote)
Verifica che la tua applicazione sia online

## Rispondi alle seguenti domande sulla configurazione di Heroku (puoi leggere la documentazione linkata sopra)
1. A cosa serve il file Procfile?
2. Qual è il comando della cli di Heroku per creare un nuovo repository su Heroku git?
3. Qual è il comando per fare il deploy su Heroku?
4. Cos'è Heroku?


