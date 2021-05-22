## Sources sur des algorithmes pseudo-aléatoires

## Comment le module random de Python est-il implémenté?
https://stackoverflow.com/questions/41998399/how-exactly-does-random-random-work-in-python

il utilise le Mersenne Twister: https://en.wikipedia.org/wiki/Mersenne_Twister

ou /dev/urandom , le générateur de nombres pseudo-aléatoires de l'OS (pour les OS sérieux genre Linux, autre chose dans windows)
(voir https://en.wikipedia.org/wiki//dev/random)

## Génréteurs de vrai aléatoire quantique de Gisin à Genève