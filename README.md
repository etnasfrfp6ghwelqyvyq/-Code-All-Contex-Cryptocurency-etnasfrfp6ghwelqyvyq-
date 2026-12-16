USD Coin (USDC) — Asset Specification

1. Asset Overview

Parameter| Value
Asset Name| USD Coin
Symbol| USDC
Asset Type| Stablecoin
Token Standard| ERC-20
Decimal Precision| 6
Base Unit| Micro-USDC
Conversion Factor| 10⁶
Reference Value| 1 USDC ≈ 1 USD

---

2. Asset Amount

Parameter| Value
Asset Amount| 10,004,001.600640 USDC
Integer Amount| 10,004,001
Fractional Amount| 0.600640
Decimal Precision| 6
Raw Units| 10,004,001,600,640
Hexadecimal| "0x91D7A8A1C80"

---

3. Unit Conversion

USDC uses six decimal places.

1 USDC = 1,000,000 Base Units

10 USDC = 10,000,000 Base Units

10,004,001.600640 USDC
=
10,004,001,600,640 Base Units

Conversion Formula

from decimal import Decimal

DECIMALS = 6

def to_base_units(amount):
    amount = Decimal(str(amount))
    return int(amount * (10 ** DECIMALS))

def from_base_units(amount):
    return Decimal(amount) / (10 ** DECIMALS)

amount = Decimal("10004001.600640")

raw_units = to_base_units(amount)

print("USDC:", amount)
print("Raw Units:", raw_units)
print("Hex:", hex(raw_units))

---

4. Numerical Representation

Format| Representation
Decimal| "10004001.600640"
Integer| "10004001600640"
Hexadecimal| "0x91D7A8A1C80"
Binary| "1001000111010111101010001010000111001000000"
Precision| "10^-6"

---

5. ERC-20 Asset Functions

The standard ERC-20 interface provides the following functions:

Function| Description
"totalSupply()"| Returns total token supply
"balanceOf(address)"| Reads an account balance
"transfer(address,uint256)"| Transfers tokens
"approve(address,uint256)"| Approves spending allowance
"allowance(address,address)"| Reads spending allowance
"transferFrom(address,address,uint256)"| Transfers approved tokens

---

6. Asset Data Structure

{
  "asset": {
    "name": "USD Coin",
    "symbol": "USDC",
    "standard": "ERC-20",
    "decimals": 6,
    "amount": "10004001.600640",
    "raw_units": "10004001600640",
    "hexadecimal": "0x91D7A8A1C80"
  }
}

---

7. Asset Precision Rules

- Use integer arithmetic for blockchain transactions.
- Never use floating-point arithmetic for token calculations.
- Preserve all six decimal places.
- Raw Units must be encoded as an unsigned integer ("uint256").
- Hexadecimal representation must not replace the original decimal value in financial records.

---

8. Security and Validation

- Verify the official token contract before interacting.
- Validate token decimals before conversion.
- Verify transaction receipts after submission.
- Do not treat simulated token balances as real USDC.
- Confirm on-chain balances independently.

---

9. Important Notice

This document describes USDC asset metadata and numerical representations.

The displayed amount is a reference value supplied for documentation and is not independently verified as an actual on-chain balance.

The official USDC token contract and its issuer remain separate from any custom ERC-20 token implementation.
