# Secret Box by ezequielgarcia-cmyk

A Docker container that prints two locked messages. Can you break both locks?

- Level 1: a Caesar lock.
- Level 2: AES-256 encryption with a password from wordlist.txt.

Each level hides a flag like FLAG{...}. Hints are printed when you run the box.

## Build and run

    docker build -t box-ezequielgarcia-cmyk https://github.com/<your-username>/secret-box.git#main
    docker run --rm box-ezequielgarcia-cmyk

## How to prove a break

Do not post the flag, the shift or the password. Open an Issue on this repository:

- Title: Level 1 broken by ezequielgarcia-cmyk (or Level 2)
- Body: only the sha256 hash of the flag, made with:

      echo -n 'FLAG{...}' | sha256sum

I will reply Confirmed if the hash matches.
