---
name: git-gpg-signing
description: Use when an agent is about to create a GPG-signed Git commit, when a commit stalls at a passphrase prompt or fails with “gpg failed to sign the data”, “No pinentry”, or “Inappropriate ioctl for device”, or when setting up separate terminal and agent password prompts on macOS.
---

# Sign Git commits from an agent

For a requested commit, check whether the command or the repository enables signing (`-S` or `git config --bool --get commit.gpgSign`). This workflow applies to Git's OpenPGP format, the default when `git config --get gpg.format` is unset. Follow the repository's existing choice of signing key and program.

When the selector below is configured, prefix the **original commit command** with `PINENTRY_USER_DATA=agent-gui`. For example:

```sh
PINENTRY_USER_DATA=agent-gui git commit -m "Fix the parser"
```

Any agent that can set an environment variable for its Git subprocess can use this convention. The value selects a prompt and contains no credential. Scope it to the agent's command so a developer typing `git commit` in their terminal keeps their usual prompt. If the machine already has working pinentry routing, use its convention.

## Recognize and recover from a signing failure

- A running commit may already be waiting for the user. If a desktop prompt is expected, tell the user to unlock the key there and wait on the original process. A cached passphrase can also let the commit finish without a prompt.
- If the command exits, read GPG's diagnostic above Git's generic signing error. A missing pinentry or inaccessible TTY points to the prompt setup below. A missing secret key, unavailable smartcard, or inaccessible GPG agent socket needs its own fix. A desktop prompt requires access to the user's local GPG agent and graphical session.
- Keep passphrase entry inside pinentry. Preserve signing and the staged changes on failure. After resolving the cause, check whether the intended commit already exists before retrying the same command. If the user cancels the prompt, stop the retry. Verify a completed commit with `git verify-commit <commit-id>`.

## Set up terminal and graphical prompts on macOS

Use this setup when the user wants both interfaces. Inspect the current `pinentry-program` in `gpg-agent.conf` under `gpgconf --list-dirs homedir`. Preserve existing configuration and custom routing. If adopting this marker on a machine with an older selector, update the selector and its agent-side marker together.

1. Locate the existing terminal pinentry and install the graphical one with `brew install pinentry-mac` if needed. Resolve both executables to absolute paths. The example below uses the Apple Silicon Homebrew prefix. Adjust it for the actual installation and keep the user's preferred terminal program.
2. Save this executable script as `pinentry-select` in the user's GnuPG home and run `chmod 700` on it. Use a user-owned location because GPG will run it whenever a key needs unlocking.

   ```sh
   #!/bin/sh
   if [ "${PINENTRY_USER_DATA:-}" = "agent-gui" ]; then
     exec /opt/homebrew/bin/pinentry-mac "$@"
   fi
   exec /opt/homebrew/bin/pinentry-curses "$@"
   ```

3. Set the single `pinentry-program` entry in `gpg-agent.conf` to the selector's absolute path, then run `gpgconf --reload gpg-agent`. Keep the marker out of the user's general shell startup files.
4. To check the routing without creating a commit or entering a passphrase, run these commands separately in the user's interactive terminal. The first should ask for confirmation in the terminal and the second in a macOS window.

   ```sh
   GPG_TTY="$(tty)" gpg-connect-agent 'GET_CONFIRMATION Terminal+prompt+test' /bye
   PINENTRY_USER_DATA=agent-gui gpg-connect-agent 'GET_CONFIRMATION Agent+prompt+test' /bye
   ```
