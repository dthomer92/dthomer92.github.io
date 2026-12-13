---
layout: post
title: "TryHackMe: Compiled"
categories: [tryhackme]
platform: TryHackMe
difficulty: Easy
tools: [file, strings, Ghidra]
summary: "Reverse engineering a password-checking binary: strings turned up the pieces, and Ghidra showed how they fit together, including a decoy comparison and a scanf format trick."
published: true
---

> Room: [Compiled](https://tryhackme.com/room/compiled). Try it yourself first. Spoilers below. Flags and passwords are redacted.

## Summary
Compiled is a reverse engineering room. There's no target machine, just a binary that asks for a password. `strings` found the interesting values (`DoYouEven%sCTF`, `__dso_handle`, `_init`) but not how they were used. Decompiling `main` in Ghidra showed a `scanf` format string that strips a fixed prefix, a decoy comparison, and the real `strcmp` that decides "Correct!".

## First look
I downloaded the file from the room and used `file` to identify it. It was an executable. Running it gave a password prompt. I entered `test` as a guess and got "Try again!".

## Static analysis: strings
Next I looked for readable text in the binary:

```
$ strings binary/* | tee scans/strings.txt
```

Most of the output is normal ELF/glibc noise. This is the part that mattered:

```
strcmp
stdout
__isoc99_scanf
fwrite
printf
...
Password: 
DoYouEven%sCTF
__dso_handle
_init
Correct!
Try again!
GCC: (Debian 11.3.0-5) 11.3.0
```

This told me a few things:
- The program reads input with `scanf` and checks it with `strcmp`.
- `DoYouEven%sCTF` is a format string (note the `%s`), not a password.
- `__dso_handle` and `_init` sat right next to the prompt strings, but both are also ordinary ELF symbol names, and they show up again later in the symbol table. From `strings` alone I couldn't tell whether they were compared against my input or just linker leftovers.

I tried each of these strings as the password. None of them worked.

## Decompiling main in Ghidra
Since `strings` didn't explain how the pieces fit, I loaded the binary into Ghidra and opened `main`:

```c
undefined8 main(void)
{
  int iVar1;
  char local_28 [32];

  fwrite("Password: ",1,10,stdout);
  __isoc99_scanf("DoYouEven%sCTF",local_28);
  iVar1 = strcmp(local_28,"__dso_handle");
  if ((-1 < iVar1) && (iVar1 = strcmp(local_28,"__dso_handle"), iVar1 < 1)) {
    printf("Try again!");
    return 0;
  }
  iVar1 = strcmp(local_28,"_init");
  if (iVar1 == 0) {
    printf("Correct!");
  }
  else {
    printf("Try again!");
  }
  return 0;
}
```

Here's how the logic works:

1. **The input format.** `scanf("DoYouEven%sCTF", ...)` means the input has to start with the literal text `DoYouEven`. Only what comes after it is stored in `local_28`. That's why typing the bare strings as the password failed: scanf never got past the prefix. This was the piece I didn't put together on my own (see below).
2. **The decoy.** The first `if` checks for `strcmp(...) >= 0` and `strcmp(...) <= 0`, which is just a roundabout way to write "equals `__dso_handle`". If it matches, the program prints "Try again!" and exits. It's bait for anyone who guesses from the `strings` output.
3. **The real check.** The only path to "Correct!" is when the stored text equals `_init`.
4. **Why "CTF" doesn't matter.** `%s` is greedy: it reads everything up to the next whitespace. It swallows the rest of the input, so the trailing `CTF` in the format string is never matched against anything. If you add `CTF` to the end of your input, it goes into the buffer and the `_init` comparison fails.

## Getting in
From Ghidra I knew `_init` was the value that mattered, but I still hadn't worked out what to do with the `DoYouEven` part of the format string. I used an outside hint to put the final password together: typing the prefix followed by the real compared value worked:

```
$ ./binary/*
Password: REDACTED
Correct!
```

## Flags
Password: `REDACTED`

## Defender's view
- **Hardcoded secrets in a binary aren't secret.** Anything compiled in can be read with `strings` or a free decompiler like Ghidra.
- **Decoys only slow down guessing.** The `__dso_handle` trap catches someone guessing blindly from `strings` output. It does nothing against someone who reads the logic, because the decoy and the real check sit side by side in the decompiled code.
- **Do it properly instead.** Store a salted hash, not the plaintext, and compare against that. Better still, do the check server-side so the secret never ships to the client at all.
- **Bonus finding:** `scanf` with a bare `%s` into a 32-byte stack buffer has no length limit. That's a buffer overflow waiting to happen. A width limit (`%31s`) or `fgets` would fix it.

## Lessons learned
- `strings` is a quick first pass, but it only shows *what* is in a binary, not *how* it's used. Decompiling `main` showed the logic.
- Read format strings carefully. Literal text in a `scanf` format is input the user has to type, not part of the stored value.
- Know how `%s` behaves. Because it's greedy, anything in the format after it (like `CTF` here) is effectively dead.
- Values that look like normal ELF symbols (`_init`, `__dso_handle`) can be used as camouflage.
