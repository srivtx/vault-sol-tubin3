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

## Design Notes

**Deposit** uses a CPI (Cross-Program Invocation) to the System Program because the user is sending SOL from their wallet, which is a normal account owned by the System Program.

**Withdraw** uses direct lamport manipulation because the vault is a program-owned PDA. The System Program cannot transfer FROM an account that carries data, so our program directly adjusts the lamport balances since it owns the vault account.

**Authority check** is enforced by Anchor's `has_one = authority` constraint, which verifies the caller is the same pubkey that initialized the vault.

## Security

- Only the vault creator can withdraw
- PDA seeds are validated on every instruction
- All state changes require a transaction signer

## License

MIT
