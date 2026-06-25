---
sidebar_label: 'LSP20 - Call Verification'
sidebar_position: 8
description: LUKSO's LSP20 - Call Verification for delegating function-call verification to another smart contract.
---

# LSP20 - Call Verification

:::info Standard Specification

[LSP20 - Call Verification](https://github.com/lukso-network/LIPs/blob/main/LSPs/LSP-20-CallVerification.md)

:::

> **Goal:** Delegate call verification to a separate contract before and after execution.

LSP20, known as Call Verification, defines a contract-to-contract verification flow. A delegating contract forwards call context to a verifier contract before execution and can optionally pass the execution result back after the call completes.

The standard isolates verification logic from business logic. That makes it possible to update the verification rules without changing the primary contract, while keeping the verification interface explicit and predictable.

## Introduction

Smart contracts often have complex requirements that need to be checked before executing a function. These requirements might change over time, adding to the complexity of managing them within the same contract.

In order to maintain the integrity and security of smart contracts, while enhancing their ability to respond to change, a mechanism that enables a contract to delegate the verification of a function call to another contract can be extremely useful. This mechanism allows those requirements to be modified, updated, or enhanced without disrupting the primary contract's functionality.

## What does this standard represent ?

The LSP20 standard addresses this issue by introducing a mechanism for delegating the verification of a function call to another contract.

![LSP20Verification](/img/standards/lsp20/LSP20-Verification.jpeg)

## Specification

The LSP20 standard defines two sections: the delegating contract and the verification-receiving contract.

### Delegating Contract

The behavior of the delegating contract is defined in the LSP20 standard. When a function in this contract is called, it should forward the call to the `lsp20VerifyCall` function implemented on the verification-receiving contract, passing the necessary arguments for verification. These arguments include:

1. Caller information
2. Amount of native tokens sent (`msg.value`)
3. Calldata provided by the caller (the function called and its arguments)

The logic verifier contract uses these arguments to perform the verification. For example, it may have logic that checks how much LYX is sent and authorizes the call based on a minimum amount sent. Alternatively, it could verify solely based on the address of the caller, irrespective of the amount of LYX sent.

Once the `lsp20VerifyCall` verifies and authorizes the call, an optional post-execution check can be performed through the `lsp20VerifyCallResult` function. The result of the executed function gets passed to the logic verifier, which allows for checks such as balance changes or other aspects of the contract.

### Verification-receiving Contract (Logic Verifier)

The logic verifier contract, which receives the delegation for verification, is required to implement the `lsp20VerifyCall` function, and `lsp20VerifyCallResult` function if it is to be used for post-execution checks.

There is no standardized logic for these functions; it is up to the implementer to decide how to use them and integrate any required logic. The parameters provide context about the call's different aspects (caller, value sent, data sent), and it is up to the implementer to decide whether to allow it or not. As mentioned, the return value of the `lsp20VerifyCall` function determines whether the `lsp20VerifyCallResult` should be invoked.

### Example Usage

**Online marketplace**

Imagine a smart contract that governs an online marketplace where users can buy and sell goods. Each transaction in this marketplace might require specific verification checks like verifying the availability of goods from the seller, confirming the buyer's payment ability, and potentially even checking the reputation score of both parties.

By leveraging the LSP20 standard, the marketplace contract can delegate these verification tasks to a separate logic verifier contract. If the marketplace wants to introduce new checks in the future such as KYC status or dispute history, it updates the logic verifier contract rather than the marketplace contract.

**Universal Profiles with Key Manager**

When a Universal Profile is owned by a Key Manager, multiple controllers can use the Universal Profile according to the permissions they are granted. Since the `owner()` of the Universal Profile is the Key Manager, direct calls are verified against the Key Manager before they are allowed to proceed.

This keeps the account interaction surface direct while preserving the ownership and permission model. The LSP20 module embedded in the Universal Profile forwards the request and calldata to the Key Manager so the caller permissions can be checked first.

This is why LSP20 matters for smart account integrations: dApps can call the Universal Profile as the account they want to interact with, while the Key Manager remains responsible for checking LSP6 permissions, Allowed Calls, value, and calldata before execution.

![LSP20 with LSP6 Key Manager](/img/standards/lsp20/LSP20-example-LSP6.jpeg)
