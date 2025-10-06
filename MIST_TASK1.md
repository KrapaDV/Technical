# MIST TASKPHASE-1

# 1 Linux Questions
Linux Luminarium Module at pwn.college.

## 1.1File Globbing
### 1.1.1. Mixing globs
 We put a few happy, but diversely-named files in /challenge/files. Go cd there and run /challenge/run, providing a single argument: a short (3 characters or less) globbed word with two * globs in it that covers every word that contains the letter p.
#### Solving :
```
cd /challenge/files
/challenge/run *p*
```
>Flag : pwn.college{87uh4HCUClU1c5dX1D0UYjGO64c.0lM3kjNxwyNyIzMwEzW}

## 1.2 Split-piping stderr and stdout
### 1.2.1 : Split pipping stderr and stdout
In this challenge, you have:
/challenge/hack: this produces data on stdout and stderr
/challenge/the: you must redirect hack's stderr to this program
/challenge/planet: you must redirect hack's stdout to this program
#### Solving :
```
/challenge/hack 2> >( /challenge/the ) | /challenge/planet
```
>Flag :pwn.college{MC9uSB16-vbndqRUmt4c6XHqwPy.QXxQDM2wyNyIzMwEzW}

# Webex
## HTML SourceCode

The source code of the webpage contains the password, which is also the flag.
>Flag : nZ^&@q5&sjJHev0


# Cryptography
## 3.2 Easy Frequency Analysis
The most common letters in the English language are E, T, A, O, I, N, S, H, R on mapping it with the emojis we get  *Ulysses* by *James Joyce*.

