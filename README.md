# vault-sol-tubin3

A simple Solana vault program built with Anchor 1.0. This program lets users deposit SOL into a vault and withdraw it later. Only the person who created the vault can withdraw.

## What This Program Does

The vault has three instructions:

1. **Initialize** - Creates two special accounts called PDAs (Program Derived Addresses). One stores who owns the vault, the other holds the SOL.

2. **Deposit** - Sends SOL from your wallet into the vault.

3. **Withdraw** - Takes SOL out of the vault and sends it back to the owner.

## Why Two Accounts?

We use two separate PDAs:
- `vault_state` - Stores the owner (authority) and bump seeds. Think of it like a ledger.
- `vault` - Actually holds the deposited SOL. Think of it like a safe box.

We split them because on Solana, accounts that hold data and accounts that hold SOL are managed differently. Keeping them separate makes the program cleaner.

## Tech Stack

- Anchor 1.0.2
- Rust
- LiteSVM for testing

## Project Structure

```
vault/
├── programs/vault/src/
│   ├── lib.rs                    # Main program
│   ├── instructions/
│   │   ├── initialize.rs         # Create vault
│   │   ├── deposit.rs            # Put SOL in
│   │   └── withdraw.rs           # Take SOL out
│   ├── state.rs                  # Vault data structure
│   ├── constants.rs              # Seed strings
│   ├── error.rs                  # Error definitions
│   └── instructions.rs           # Module exports
├── programs/vault/tests/
│   └── test_initialize.rs        # All tests
├── Anchor.toml
├── Cargo.toml
└── README.md
```

## How to Build

Make sure you have Rust, Solana CLI, and Anchor installed.

```bash
anchor build
```

This compiles the program and puts the output in `target/deploy/vault.so`.

## How to Test

Tests are written in Rust using LiteSVM, which is a fast simulator that runs the Solana runtime on your machine without needing a validator.

```bash
cargo test
```

You should see all 5 tests pass:

```
running 5 tests
test test_initialize ... ok
test test_deposit ... ok
test test_withdraw ... ok
test test_withdraw_unauthorized_fails ... ok
test test_vault_flow ... ok

test result: ok. 5 passed; 0 failed
```

Screenshot of passing tests:

![All tests passing](test.png)

## What The Tests Cover

| Test | What it checks |
|------|---------------|
| test_initialize | Vault PDAs get created correctly |
| test_deposit | SOL moves from user to vault |
| test_withdraw | SOL moves from vault back to owner |
| test_withdraw_unauthorized_fails | Random users cannot steal funds |
| test_vault_flow | Full workflow from start to finish |

## Key Design Decisions

### Deposit uses a CPI

When you deposit, we call the System Program's transfer instruction. This works because the user is sending SOL from their wallet (a normal account) to the vault.

### Withdraw uses direct lamport manipulation

When you withdraw, we do NOT call the System Program. Instead we directly add and subtract lamport balances. We have to do this because the vault is a program-owned account that carries data (the 8-byte Anchor discriminator). The System Program refuses to transfer FROM an account that has data.

### Authority check

We use Anchor's `has_one = authority` constraint. This automatically checks that the person calling withdraw is the same person who called initialize. If not, the transaction fails.

## Bugs We Fixed

This project started as a broken beginner vault. Here are the main issues we fixed:

1. **CpiContext::new signature changed in Anchor 1.0** - It now takes a Pubkey instead of AccountInfo. We added `.key()` to get the program ID.

2. **Account space was too small** - The original code allocated 41 bytes but VaultState needs 42 bytes (8 for discriminator + 32 for authority + 1 + 1 for bumps). We added the missing `+ 1`.

3. **Withdraw tried to use System Program CPI** - This fails because the vault account has data. We switched to direct lamport manipulation.

4. **AccountInfo is deprecated** - Anchor 1.0 wants `UncheckedAccount` with a `/// CHECK:` doc comment explaining why no validation is needed.

5. **Test signer flags** - The generated `to_account_metas(None)` did not mark the signer correctly. We built AccountMeta lists manually.

6. **Semicolon after Ok(())** - In Rust, `Ok(());` with a semicolon returns unit instead of Result. We removed the semicolon.

## Security

- Only the vault creator can withdraw
- PDA seeds are validated on every instruction
- All state changes require a transaction signer

## License

MIT
