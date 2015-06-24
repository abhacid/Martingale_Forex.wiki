# La vie d'un développeur de robots

![casse tête mathématique](http://dpaninfor.fr/Captures/casse-tete-mathematique.jpg)

C'est pas facile d'être un programmeur de robot, à chaque modification de code vous êtes confronté au problème de débug avec une plateforme de trading qui en fait qu'à sa tête, sans compter les difficultés pour calculer correctement les take profit, stop loss et money management. Voici un exemple :

## exemple de calcul
le robot prends au maximum `max` positions la première position est de `f` lots au prix `p` et les suivantes de `(1+k*alpha)f`, `k` variant de `1` à `k-1`, `alpha` est ici le coefficient de martingale. les prix successifs de prises de positions seront : `p, p+s, p+2s,...,p+(k-1)s`. Le `stop loss` pour la position moyenne est fixé et le `risk` en % aussi. Chaque position est prise avec un écart de `s` pips de gain par rapport à la dernière position prise.

Comment calculer `f` afin que les pertes maximum ne dépassent pas `risk` % du capital initial `Capital`.

## Je suis courageux, si si!
Bien, j'ai de l'aspirine et des livres de maths qui me disent :

`1 + 2 + ... + n = n ( n + 1 ) / 2`

`1^2 + 2^2 + 3^2 + 4^2 + ... + n^2 = n(n + 1)(2n + 1) / 6`

C'est normalement tout ce dont j'ai besoin pour faire ce calcul. Je connais le `stop Loss` par rapport à la position moyenne, donc si je connais le volume de cette position ainsi que le prix moyen, je peux calculer la perte maximum et en déduire `firstVolume`.

la somme de volume maximum des `max` positions est

`Sv=f+(1+alpha)f+...+(1+(max-1)*alpha)f = `

avec la première formule ci-dessous cela donne :

`Sv=max*f*(1+alpha*(max-1)/2)`

la somme pondérée par les volume des prix des positions prises est :

`Spv=p*f+(p+s)(1+alpha)f+(p+2s)(1+2*alpha)f+...+(p+(max-1)s)(f+(max-1)alpha*f)`

sympathique non ?

Bien avec une aspirine de plus et le fameux courage je trouve après développement et factorisation :

`Spv=max*p*f+((max(max-1))/2)(alpha*p*f+s*f)+(max-1)*max(2*max-1) / 6`

Le prix moyen est donc 

`Spv/Sv`

Voilà, il faut maintenant trouver le `f` maximum à ne pas dépasser pour respecter `risk` % de perte maximum du capital initial. _Je cherche et je termine l'article après... _
