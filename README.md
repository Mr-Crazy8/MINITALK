# minitalk

Two C programs that talk to each other with only two signals. The client sends a message bit by bit, and the server puts it back together. It is a project from 1337, the 42 school in Morocco.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/signals-dark.svg"><img src="assets/signals-light.svg" width="100%" alt="The client sends the word hi as ones and zeros. After 8 bits, a letter appears on the server."></picture>

A letter is 8 bits. For a 1 the client sends `SIGUSR1`, and for a 0 it sends `SIGUSR2`. After 8 signals the server has one letter and prints it.

## Run it

```sh
git clone https://github.com/Mr-Crazy8/MINITALK.git
cd MINITALK
make
./server
```

The server shows its process number (PID) and waits. Open a second terminal in the same folder and send a message to that number:

```sh
./client 12345 "hi"
```

Replace `12345` with the number you see. The client accepts numbers from 100 to 99999.

## The bonus version

```sh
make bonus
./server_bonus
```

Send messages to it with `./client_bonus`. It does two more things:

- **All characters:** it understands UTF-8, so Arabic letters and emojis arrive too. The first version only prints plain ASCII.
- **An answer:** when the whole message has arrived, the server sends a signal back and the client prints `Done`.

## How it works

- **Sending:** the client goes through the 8 bits of each character, from left to right, and calls `kill` once per bit. It waits 0.5 ms after each signal so the server can keep up.
- **Receiving:** the server moves the bits it has one place to the left, then adds the new one.
- **Knowing who is talking:** `sigaction` with `SA_SIGINFO` gives the server the sender's PID. If another client starts, the server drops the unfinished letter and starts again.

Made by [Anas El Mendili](https://github.com/Mr-Crazy8).
