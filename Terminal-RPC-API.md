## Launching the Go-Summercash Terminal

On Launch:

```zsh
go run main.go --terminal
```

After Launch (must have RPC API enabled):

```zsh
go run main.go --terminal --rpc-address 127.0.0.1
```

### Namespaces

#### Accounts

Creating a new Accounts:

```Go
accounts.NewAccount() // Returns account address and private key
```

Creating a new Contract Account:

```Go
accounts.NewContractAccount() // Returns account address and private key
```

Listing all Local Accounts:

```Go
accounts.GetAllAccounts() // Returns all account addresses separated by commas
```

Logging an Account's Contents:

```Go
accounts.String(0x040123456) // Replace with account address; returns account JSON value
```

Logging an Account's Hex Byte Value:

```Go
accounts.Bytes(0x040123456) // Replace with account address; returns account hex encoding (prefixed with 0x)
```

#### Crypto

Hashing via Sha3:

```Go
crypto.Sha3(despacito) // Returns hex-encoded sha3 hash of input (no 0x)
```

Hashing via Sha3d:

```Go
crypto.Sha3d(despacito) // Returns hex-encoded sha3d hash of input (no 0x)
```

Hashing via Sha3n:

```Go
crypto.Sha3n(despacito, n) // Replace n with num of repeated hashes; returns hex-encoded sha3n hash of input (no 0x)
```

#### Config

Creating a new Chain Config:

```Go
config.NewChainConfig("genesis.json") // Replace with genesis file path; returns JSON value of initialized config
```

Logging the Hex Byte Value of a Config:

```Go
config.Bytes() // Returns hex-encoded config byte value (has 0x)
```

Logging the JSON String Value of a Config:

```Go
config.String() // Returns JSON config string value
```

Obtaining the Total Circulating Supply From a Config:

```Go
config.GetTotalSupply() // Returns decimal total supply
```

#### Transactions

Creating a New Transaction:

```Go
transaction.NewTransaction(sender_address, recipient_address, amount) // Returns transaction hash
```

Signing a Transaction:

```Go
transaction.SignTransaction(0x040123456) // Replace with transaction hash; returns transaction signature JSON value
```

Publishing a Transaction:

```Go
transaction.Publish(0x040123456) // Replace with transaction hash; returns success/error message
```

Logging the JSON String Value of a Transaction:

```Go
transaction.String(0x040123456) // Replace with transaction hash; returns JSON tx string value
```

Verifying a Transaction's Signature:

```Go
transaction.VerifyTransactionSignature(0x040123456) // Replace with transaction hash; returns bool
```