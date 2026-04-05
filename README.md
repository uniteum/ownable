# Ownable

> Basic single-owner access control

## Overview

This is a verbatim port of OpenZeppelin's Ownable contract (v5.0.0), with only the Solidity pragma updated to `^0.8.30` and the import path adjusted for the Uniteum [context](https://github.com/uniteum/context) submodule. Part of the Uniteum library collection alongside [context](https://github.com/uniteum/context), [erc20](https://github.com/uniteum/erc20), and [clones](https://github.com/uniteum/clones).

## Features

- **Single owner**: One account with exclusive access to restricted functions
- **Transferable**: Ownership can be transferred via `transferOwnership()`
- **Renounceable**: Ownership can be permanently removed via `renounceOwnership()`
- **Solidity 0.8.30**: Modern Solidity with custom errors

## Installation

### Foundry

```bash
forge install uniteum/ownable
```

### Git Submodule

```bash
git submodule add https://github.com/uniteum/ownable lib/ownable
```

## Usage

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.30;

import {Ownable} from "ownable/Ownable.sol";

contract MyContract is Ownable {
    constructor() Ownable(msg.sender) {}

    function restricted() external onlyOwner {
        // only the owner can call this
    }
}
```

## What's Included

### Ownable.sol

- `owner()` — Returns the current owner address
- `onlyOwner` modifier — Restricts function access to the owner
- `transferOwnership(address)` — Transfers ownership to a new account
- `renounceOwnership()` — Permanently removes the owner
- `_checkOwner()` — Internal ownership check
- `_transferOwnership(address)` — Internal transfer without access restriction
- `OwnableUnauthorizedAccount` error — Reverts on unauthorized access
- `OwnableInvalidOwner` error — Reverts on invalid owner (e.g. `address(0)`)
- `OwnershipTransferred` event — Emitted on every ownership change

## Dependencies

- [context](https://github.com/uniteum/context) — Execution context abstraction

## License

MIT License — Copyright (c) 2026 Uniteum

Based on OpenZeppelin Contracts (MIT License)

## Related Libraries

- [context](https://github.com/uniteum/context) — Execution context for meta-transactions
- [erc20](https://github.com/uniteum/erc20) — ERC20 token implementation
- [clones](https://github.com/uniteum/clones) — Minimal proxy deployment (EIP-1167)

## Version

Ported from OpenZeppelin Contracts v5.0.0

Solidity: ^0.8.30
