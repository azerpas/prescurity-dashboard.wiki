## initialisation de la blockchain

1. Cloner le dossier ethereum dans votre librairie pour cela taper la commande :
```
brew tap ethereum/ethereum
```
2. Installer ethereum :

```
brew install ethereum
```

3. Creer un dossier et se situer dedans :

```
mkdir -p ethereum-tutorial && cd ethereum-tutorial
```

4. Creer un fichier priver dans le dossier précédent :

```
mkdir -p private && cd private
```

5. Génerer le block générique :
* taper la commande et insérer votre nom de blockchain à l'intérieur :

```
puppeth
```

+ La vous allez répondre à une série de question pour générer le block générique et ensuite l'exporter.Les réponses dans l'orde sont :
```
		1. 2
		2. 1
		3. 1
		4. 0x
		5. 
		6.4224
		7.2
		8.2
```
	Notre block générique est crée et exportées.Maintenant vous pouvez quitter puppeth avec ^C

6. Maintenant nous allons initialiser la blockchain avec la commande suivante(où vous remplacer blockchain.json par le nom_de_votre_blockchain.json) :

```
geth —datadir ~/ethereum-tutorial/private init blockchain.json
```

7. Nous allons créer les différent comptes qui vont nous servir dans le blockchain ici créer en 3 avec la commande suivante et taper le mot de passe de ce compte après : 

```
geth —datadir . account new
```

Pour voir les différents comptes que vous avez :

```
geth —datadir . account list
```

8. Nous allons écrire le script qui permet de démarrer la blockchain .Pour cela, il faut créer un fichier startnode.sh dans le dossier priver et éditer le avec le code suivant(pour l'éditer utiliser un éditeur comme vi, nano) :

```
geth --allow-insecure-unlock --networkid 4224 --mine --miner.threads 1 --datadir "~/ethereum-tutorial/private" --nodiscover --rpc --rpcport "8545" --port "30303" --rpccorsdomain "*" --nat "any" --rpcapi eth,web3,personal,net --unlock 0 --password ~/ethereum-tutorial/private/password.sec --ipcpath « ~/Library/Ethereum/geth.ipc »
```

Maintenant, vous devez rendre executable ce fichier pour cela utiliser cette commande :

```
chmod +x startnode.sh
```

9. Créer le fichier password.sec ou vous aller écrire le mot de passe de votre premier compte créer

10. Maintenant exécuter le script avec la commande suivant :

```
 ./startnode.sh
```

après avoir lancer cette commande, votre chaine va créer les différent DAG qui est une structure mathématiques.Après avoir créer tout les DAGs, il va commencer à miner et vous verrez apparaitre ceci :

```console
INFO [06-22|11:16:21.130] Commit new mining work                   number=890 sealhash=a652ca..d6a194 uncles=0 txs=0 gas=0 fees=0 elapsed="306.445µs"
INFO [06-22|11:16:30.064] Successfully sealed new block            number=890 sealhash=a652ca..d6a194 hash=0fdc00..dfd79b elapsed=8.933s
INFO [06-22|11:16:30.064] 🔗 block reached canonical chain          number=883 hash=a769b4..3878c9
INFO [06-22|11:16:30.064] 🔨 mined potential block                  number=890 hash=0fdc00..dfd79b
```


11. ouvrez un nouveaux terminal et taper la commande suivante pour effectuer la connection entre javascript et la blockchain :

> geth attach

12.Annexe de commande pour la blockchain : 
```js
	voir tout les accounts dans la blockchain :
	eth.accounts

	Pour voir ce que chaque compte possède :
	eth.getBalance(eth.accounts[0])

	Pour convertir en ether :
	web3.fromWei(eth.getBalance(eth.accounts[0]), "ether")

	stoper de miner :
	miner.stop()

	redémarrer le minage :
	miner.start()

	faire des transaction au compte 1 :
	eth.sendTransaction({from: eth.coinbase, to: eth.accounts[1], value: web3.toWei(10, "ether")})
```

       
