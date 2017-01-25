# Elementary Prime Number Routines in Pure Python
Though developed for personal purposes, this may be usefull for others.

## Design Principles
Design principles were
* stay pure Python, but be as performant as possible
* no hard coded limits for available primes
* simple user interface: be cli invokable
* easy to extend

## Features
On import, a zipfile containing previously calculated / known primes will be loaded. On object deletion, the array of primes is again zipped and stored back (when changes occurred only). This happens without user intervention.

One can request factorization of arbitrary positive integers, find the next larger prime (twin) for a given number and counts of primes (primes twins) below a given number.
