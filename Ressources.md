## Sources sur des algorithmes pseudo-aléatoires

## Généralités sur les nombres aléatoires

* Wikipedia https://en.wikipedia.org/wiki/Random_number_generation

* Les nombres pseudo-aléatoires http://math.univ-lyon1.fr/~jberard/genunif-www.pdf

* Générer des nombres pseudo-aléatoires https://en.wikipedia.org/wiki/Pseudorandom_number_generator

  Cet article Wikipedia a une excellente bibliographie à la fin avec des liens vers **des articles scientifiques que nous devrions lire** - voir les liens avec le logo "pdf" - tous téléchargeables librement!

## Algorithmes PRNG

En gros on a les LCG (Linear Congruent Generator) puis les LFSR (Linear Feedback Shift Register) comme grandes familles, avec le Mersenne Twister et plus récemment le Xorshift comme les variantes les plus populaires.

Comparaison des trois: https://www.csuohio.edu/sites/default/files/Programmatic%20Entropy%20Exploring%20the%20Most%20Prominent%20PRNGs_0.pdf

> https://www.math.arizona.edu/~tgk/mc/book_chap3.pdf

> https://www.geeksforgeeks.org/pseudo-random-number-generator-prng/

> http://people.scs.carleton.ca/~maheshwa/courses/4109/Seminar11/Pseudorandom_number_generation_QiuliangTang_revision.pdf

> https://www.sciencedirect.com/topics/computer-science/mersenne-twister <-- mersenne twister

> https://aip.scitation.org/doi/10.1063/1.5078620  <-- PRNG vs vraies suites chaotiques

## Comment le module random de Python est-il implémenté?
https://stackoverflow.com/questions/41998399/how-exactly-does-random-random-work-in-python

doc officielle: https://docs.python.org/3/library/random.html

il utilise le Mersenne Twister: https://en.wikipedia.org/wiki/Mersenne_Twister
d'après la doc, ceci est efficace pour des simulations (Monte-Carlo, etc.) mais pas "cryptographiquement sûr"

pour de l'aléatoire plus sûr, c'est avec le générateur de nombres pseudo-aléatoires de l'OS, soit /dev/urandom Linux, CryptGenRandom dans Windows - dans les deux cas en utilisant du TRNG (True RNG) en concaténant différentes sources d'"entropie" du Hardware

## TRNG
https://en.wikipedia.org/wiki/Hardware_random_number_generator

C'est la base de /dev/random dans Linux et CryptGenRandom dans Windows, des générateurs de "vrai" aléatoire, utiles soit pour créer des seed de séquences PRNG, soit pour de l'aléatoire niveau crypto

## historique
Von Neumann a créé le premier "PRNG" pour un ordinateur:
https://en.wikipedia.org/wiki/Middle-square_method
pas du tout efficace, il permet de comprendre le principe de base

## Générateurs de vrai aléatoire quantique de Gisin à Genève
Comparaison entre "True Random Numbers Generators" classique et quantique: https://marketing.idquantique.com/acton/attachment/11868/f-64900ef6-6e7e-4b4c-a9f9-c912a2cfde59/1/-/-/-/-/Classical%20RNG%20Vs%20QRNG_White%20Paper.pdf
Exemple d'utilisation: Loterie Romande: https://marketing.idquantique.com/acton/attachment/11868/f-0224/1/-/-/-/-/Swiss%20Lottery_QRNG%20Use%20Case.pdf