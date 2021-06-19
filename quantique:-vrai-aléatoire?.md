# Eléments intéressant sur _true random number generator (TRNG)_:

Source: https://en.wikipedia.org/wiki/Hardware_random_number_generator

## Source du TRNG:
A hardware random number generator (HRNG) or true random number generator (TRNG) is a device that generates random numbers from a physical process, rather than by means of an algorithm. Such devices are often based on microscopic phenomena that generate low-level, statistically random "noise" signals, such as [thermal noise](https://en.wikipedia.org/wiki/Johnson%E2%80%93Nyquist_noise), the [photoelectric effect](https://en.wikipedia.org/wiki/Photoelectric_effect), involving a beam splitter, and other quantum phenomena.

## Fonctionnement abstrait TRNG:
A hardware random number generator typically consists of a transducer to convert some aspect of the physical phenomena to an electrical signal, an amplifier and other electronic circuitry to increase the amplitude of the random fluctuations to a measurable level, and some type of analog-to-digital converter to convert the output into a digital number, often a simple binary digit 0 or 1. By repeatedly sampling the randomly varying signal, a series of random numbers is obtained.

## Pas assez rapide? -> Seed TRNG + algo PRNG:
Hardware random number generators generally produce only a limited number of random bits per second. In order to increase the available output data rate, they are often used to generate the "seed" for a faster cryptographically secure pseudorandom number generator, which then generates a pseudorandom output sequence at a much higher data rate.