# StackDice - QuantumDice Protocol

A cryptographically secure randomness engine that leverages multi-dimensional entropy harvesting for provably fair on-chain randomization in the Stacks ecosystem.

## Overview

QuantumDice Protocol represents a paradigm shift in blockchain randomness generation. By harvesting entropy from multiple blockchain dimensions including Stacks consensus layer, Bitcoin burn chain, transaction metadata, and temporal states, it creates an unpredictable and tamper-resistant source of randomness.

## Key Features

### 🔮 Multi-Dimensional Entropy Harvesting
- **Primary Nexus**: Current Stacks block header hash
- **Shadow Nexus**: Previous Stacks block header hash  
- **Pyroclastic Layer**: Bitcoin burn chain header hash
- **Catalyst Signature**: Transaction sender address
- **Temporal Anchoring**: Block height validation
- **Chaos Reservoir**: Evolving entropy accumulator

### 🛡️ Security Mechanisms
- **Temporal Collision Protection**: Prevents same-block manipulation attacks
- **Entropy Evolution**: State changes with each randomness generation
- **Cryptographic Fusion**: SHA-256 based entropy combination
- **Boundary Validation**: Comprehensive input validation

### ⚡ Performance Optimized
- **Efficient Buffer Operations**: Optimized byte manipulation
- **Minimal Gas Consumption**: Streamlined entropy processing
- **State Minimization**: Compact storage footprint

## API Reference

### Core Functions

#### `roll-quantum-die`
```clarity
(roll-quantum-die (entropy-seed (buff 32)) (upper-threshold uint)) -> (response uint uint)
```
Generates quantum randomness between 0 and `upper-threshold` (inclusive).

**Parameters:**
- `entropy-seed`: User-provided 32-byte entropy catalyst
- `upper-threshold`: Maximum value for random output

**Returns:** Random uint value or error code

#### `roll-bounded-quantum`
```clarity
(roll-bounded-quantum (entropy-seed (buff 32)) (lower-bound uint) (upper-bound uint)) -> (response uint uint)
```
Generates quantum randomness within specified dimensional boundaries.

**Parameters:**
- `entropy-seed`: User-provided 32-byte entropy catalyst
- `lower-bound`: Minimum value (inclusive)
- `upper-bound`: Maximum value (inclusive)

**Returns:** Random uint value within bounds or error code

#### `inspect-chaos-reservoir`
```clarity
(inspect-chaos-reservoir) -> (buff 32)
```
Returns current chaos reservoir state for entropy verification.

## Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| 200 | `ERR_BOUNDARY_VIOLATION` | Invalid range parameters |
| 201 | `ERR_NULL_SPECTRUM` | Zero or negative range specified |
| 202 | `ERR_TEMPORAL_COLLISION` | Same-block manipulation attempt |

## Usage Examples

### Basic Dice Roll
```clarity
;; Roll a 6-sided die
(contract-call? .quantum-dice roll-quantum-die 0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef u5)
;; Returns: (ok u3) - Random value 0-5
```

### Range-Based Generation
```clarity
;; Generate number between 10-50
(contract-call? .quantum-dice roll-bounded-quantum 
  0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef 
  u10 
  u50)
;; Returns: (ok u27) - Random value 10-50
```

### Lottery Number Generation
```clarity
;; Generate lottery numbers (1-99)
(map 
  (lambda (seed-offset) 
    (contract-call? .quantum-dice roll-bounded-quantum 
      (sha256 (concat base-seed (uint-to-buff seed-offset)))
      u1 u99))
  (list u1 u2 u3 u4 u5))
```

## Security Considerations

### Entropy Quality
The protocol combines multiple high-entropy sources to ensure cryptographic randomness quality. Each source contributes unique unpredictability:

- **Block hashes**: Provide proof-of-work derived entropy
- **Transaction context**: Adds caller-specific randomness
- **Temporal state**: Prevents replay attacks
- **Evolving reservoir**: Maintains long-term unpredictability

### Attack Resistance
- **MEV Protection**: Multi-block entropy prevents single-block manipulation
- **Temporal Anchoring**: Prevents transaction replay exploitation
- **State Evolution**: Each call changes internal entropy state

### Best Practices
1. Use unique entropy seeds for each randomness request
2. Combine with application-specific entropy when possible
3. Validate ranges before calling functions
4. Handle error cases appropriately

## Integration Guide

### Smart Contract Integration
```clarity
(define-constant DICE_CONTRACT .quantum-dice)

(define-public (play-game (user-seed (buff 32)))
  (let ((dice-roll (unwrap! (contract-call? DICE_CONTRACT roll-quantum-die user-seed u5) (err u999))))
    ;; Game logic using dice-roll value
    (ok dice-roll)))
```

### Frontend Integration
Generate entropy seeds using web3 wallet signatures or user interactions combined with client-side randomness.


## Contributing

Contributions welcome. Please ensure all entropy sources maintain cryptographic quality and security properties.

