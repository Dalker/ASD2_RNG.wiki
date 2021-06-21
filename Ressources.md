## Sources sur des algorithmes pseudo-aléatoires

## Généralités sur les nombres aléatoires

* Wikipedia https://en.wikipedia.org/wiki/Random_number_generation

* Les nombres pseudo-aléatoires http://math.univ-lyon1.fr/~jberard/genunif-www.pdf

* Générer des nombres pseudo-aléatoires https://en.wikipedia.org/wiki/Pseudorandom_number_generator

  Cet article Wikipedia a une excellente bibliographie à la fin avec des liens vers **des articles scientifiques que nous devrions lire** - voir les liens avec le logo "pdf" - tous téléchargeables librement!

## Algorithmes

> https://www.math.arizona.edu/~tgk/mc/book_chap3.pdf

> https://www.geeksforgeeks.org/pseudo-random-number-generator-prng/

> http://people.scs.carleton.ca/~maheshwa/courses/4109/Seminar11/Pseudorandom_number_generation_QiuliangTang_revision.pdf

## Comment le module random de Python est-il implémenté?
https://stackoverflow.com/questions/41998399/how-exactly-does-random-random-work-in-python

il utilise le Mersenne Twister: https://en.wikipedia.org/wiki/Mersenne_Twister

ou /dev/urandom , le générateur de nombres pseudo-aléatoires de l'OS (pour les OS sérieux genre Linux, autre chose dans windows)
(voir https://en.wikipedia.org/wiki//dev/random)

## Générateurs de vrai aléatoire quantique de Gisin à Genève
Comparaison entre "True Random Numbers Generators" classique et quantique: https://marketing.idquantique.com/acton/attachment/11868/f-64900ef6-6e7e-4b4c-a9f9-c912a2cfde59/1/-/-/-/-/Classical%20RNG%20Vs%20QRNG_White%20Paper.pdf
Exemple d'utilisation: Loterie Romande: https://marketing.idquantique.com/acton/attachment/11868/f-0224/1/-/-/-/-/Swiss%20Lottery_QRNG%20Use%20Case.pdf