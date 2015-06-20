# Martingale_Forex : martingale et moyenne

![Statistiques de gains et pertes selon l'heure du jour](http://dpaninfor.fr/Captures/gain%20et%20pertes%20selon%20l'heure%20(martingale_Forex).jpg)
> Statistiques sur la version du robot de la branche github martingale ([3b74e51](https://github.com/abhacid/Robot_Forex/commit/3b74e51718d21c6ee19b8ca5b91b775628b2b768))
***

## Sommaire
Ce projet permet d'écrire un robot de trading basé sur un exemple [Robot_Forex](http://ctdn.com/algos/cbots/show/225) de base écrit par [imWald](http://ctdn.com/users/profile/imWald) sur le dépôt de code source [CTDN](http://ctdn.com).

C'est suite à une demande d'un trader **Antoine C** qui souhaitait ajouter un stop-Loss à ce robot que j'ai commencé l'étude puis la modification de ce dernier. De fil en aiguille j'y ai ajouté d'autres caractéristiques et améliorations.

## Stratégie de Martingale_Forex
Ce robot est une martingale cela signifie qu'il augmente le volume de ses prises de positions lorsqu'il perd afin de moyenner à la hausse ou à la baisse selon qu'il achète ou qu'il vend. le coefficient de martingale `martingaleCoeff` permet de définir le multiplicateur de volume; s'il est à `1` le volume augmente d'une unité du volume initial `FirstLot` ou de façon générale il augmente de `martingaleCoeff*FirstLot`.

Un stop loss et un take profit est appliqué sur chacune des positions mais en se basant sur le prix moyen, c'est à dire le barycentre des prises de positions : `somme(prix*volume)/somme(volume)`.

Pour décider à partir de quel niveau de perte on prends une nouvelle position, on estime l'écart `prix max-prix min` sur une période de 25 bougies et on divise cet écart par 'Max Orders' ce qui donne une grille dont l'écartement varie en fonction de la volatilité des prix, elle est de plus en plus resserrée lorsque la volatilité diminue.

## Utilisation
D'un point de vue pratique, il est recommandé de cloner la solution dans le répertoire C:\Users\{user}\Documents\cAlgo\Sources\Robots. Cela permettra une intégration parfaite entre cAlgo, Visual studio et Github.
Après avoir compilé le programme sous visual studio 2013, allez dans cAlgo et créez une instance EURUSD avec les paramètres suivants (non optimisés) : 

## Epreuve (il ne s'agit pas des meilleurs paramètres):

_**Symbol = EURUSD,**_

_**Timeframe = m5,**_

_**Money Management (%) = 3**_ représente le risque maximum en % de perte du capital initial du compte de trading,

_**Take Profit = 10**_ représente le profit en PIPS si la position est gagnante sans utilisation de la martingale,

_**Profit Factor = 5**_ représente le rapport (Stop Loss)/(Take Profit),

_**Martingale = 0.3**_ représente le coefficient de martingale : volum2 = volum1*(1+Martingale),

_**Max Orders = 6**_ représente le nombre maximum de positions ouvertes.

## Backtests : 

 _**plateforme		:	cAlgo version 1.30.58489

 _**Robot			:	Martingale_Forex v1.3.1.2

 _**Capital initial	:	10 000€

 _**Flux de données	:	Tick data from server (accurate)

 _**Commission		:	30 per Million

 _**Résultats		:	50 409 069€

 _**Durée                  :   entre le 01 Mai 2015 et le 21 Juin 2015.

***

## Commentaires
### **cAlgo_Fanatic - February 27, 2013 @ 14:47**
You might want to use labels (see http://ctdn.com/forum/whats-new/labels-and-a-new-method-to-create-orders) or a List (see http://ctdn.com/forum/calgo-reference-samples/56) for the positions opened by each robot in order to control only the positions of each robot. GetPositionsSide() loops through all the positions under the account and if one currency has the opposite direction of the other then it returns -1, thus not effectively controlling the direction of each currency and resulting in no action. If you need help with the code please post a question in the Robot (cBot) Development Support section of the forum (http://ctdn.com/forum/cbot-support).

### **tradermatrix - February 28, 2013 @ 02:00**
can you explain: [Parameter(DefaultValue = 300)] public int PipStep { get; set; }. the trailing stop does not work merci

### **imWald - February 28, 2013 @ 17:31**
this is not a trailing stop, this the value for open the next trade if the markt goes in the "wrong" direction (martingale part).

### **Pablo0 - March 25, 2013 @ 03:18**
I am impressed about results of this robot in backtesting, especially GBPUSD and I want to ask you if you could tell something more about it. What is the purpose of your robot's strategy? Do you use it with live / demo account successfully? I have the impression that it works a bit differently than in backtesting but it may be due to interruptions in his work when I'm not online 24H. Thank you in advance!
 
### **susantasaren - March 31, 2013 @ 20:45**
Can you share some more info about this robot? Thanks.
 
### **RaphBok - April 25, 2013 @ 16:51**
Hi, how does this system choose it's entries, and exits? Does it pick the direction for it's entries based on a trailing stop parameter, or moving average, etc? Also, once an order is filled I do not see any changes to the stop loss (it remains at "-") so how are stops triggered (just 5 pips against the trade)? And if the previous trade was a loser then are new trades always opened in the opposite direction, but with 2x the lots of the previous trade (Martingale)?

### **ergoefarmogi - June 21, 2013 @ 15:09**
Can you add trailing stop and stop loss at robot? Thanks

### **fomega - September 18, 2013 @ 16:01**
Hi, there is someone that use this indicator in real account?

### **fomega - September 18, 2013 @ 16:06**
sorry mates, i mean this robot...
 
### **jeex - October 22, 2013 @ 15:18**
This is a hedging robot that opens new trades based upon average values of other open trades.
It works fine on the main pairs in backtesting but it has a flaw: after and during the test you see beautifull results, but there can remain some open trades with ultra high losses, as it doesn't close trades with a stop loss. As soon as you add a stoploss to the trades, the results will probably fall dramatically, because trades are not in balance anymore.
Have not tested this live, but that is what the code teaches me. It has no real strategy than hedging. Quite a risk.
 
### **gerardeur - November 01, 2013 @ 19:48**
Hello,
I understand everything about this martingal but tralstart and tralstop. Someone can tell me what this is for?
 
Thank you for your answer.
 
### **gerardeur - November 07, 2013 @ 20:52**
Please guys!!!! Tralstart and Tralstop!?
:(

### **ryuji - June 06, 2014 @ 09:49**
I am a beginner. We try in five steps. When the big announcement, I'll try to stop. It is a very good performance, but what if you have five or more away in the opposite direction, without creating a stop-loss, in both dollars and if you began to step in the opposite direction? But is the wrong way. . Is it possible to add a tag? I want to try.

### **tynamite - November 06, 2014 @ 08:16**
This cbot is really fine- it starts with a minimum of 10000 units.
I want to work with smaller amounts and to start with an amout of 1000 units.
Can anybody tell me how to change the cbots definitions ?
Thanks for your support !
 

### **Juddly01 - December 28, 2014 @ 12:38**
Hi CTDN Team and Members,
 
Does anyone have five minutes to fix this code?
I've had a go but I'm a beginner and pretty lame.
I cleaned up all the Account.Positions, TickSize and Trade.ModifyPosition warnings.
I replaced the Trade.CreateBuyMarketOrder.
Im stuck on the if (Trade.IsExecuting)
And the 2nd batch of Trade.Create
There must be a bug elsewhere also as the Tral_Start and Tral_Stop Parameters seem to have absolutely no effect.
Any help would be really appreciated and I think you guys could probs fix it in 3mins flat.
Its actually a good Bot even with the bugs and I'm curious to see its results when working as originally designed.
It would be a shame to leave a broken Bot in the library.
Thanks guys,
 
Juddly

### **3104134 - June 14, 2015 @ 19:32**
**@Juddly01**
The problem is
ExecuteMarketOrder (TradeType.Buy, Symbol, OrderVolume);
replace by
Trade.CreateBuyMarketOrder(Symbol, OrderVolume);