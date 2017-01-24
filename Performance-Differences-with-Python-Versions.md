Just a few notes on differences I observed using this program with different Python versions.

With an empty `primenumbers.zip` store I invoked method `nextprime` for parameter number 5 million. This forces the `primes` array to be built from scratch up to a prime number exceeding 5 million.

* 71 seconds under Python 2.7 32bit
* 45 seconds under Python 3.5 64bit
* 29 seconds under Python 3.6 64bit