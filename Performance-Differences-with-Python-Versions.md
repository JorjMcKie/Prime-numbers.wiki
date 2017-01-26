Just a few notes on differences I observed using this program with different Python versions.

With an empty `primenumbers.zip` store I invoked method `nextprime` for parameter number 5 million. This forces the `primes` array to be built from scratch up to a prime number exceeding 5 million (5'001'001). Performance differences between Python versions and their bitness, as well as different primality test algorithms are quite remarkable.

Test machine was Windows 10 64bit, AMD 4 GHz, 8 GB memory.

Interestingly, about the same profile came out, when using an Intel-based (i7-6700) Win 10 laptop with only 2.6 GHz, but 16 GB memory and a Win system SSD. The (Intel) laptop even showed a slightly better performance, which probably goes back to the Python versions being installed on the SSD system disk.

## Using Eratosthenes' Sieve
* 71 seconds under Python 2.7 32bit
* 45 seconds under Python 3.5 64bit
* 29 seconds under Python 3.6 64bit

## Using Deterministic Miller-Rabin-Test
* 40 seconds under Python 2.7 32bit
* 24 seconds under Python 3.5 64bit
* 21 seconds under Python 3.6 64bit