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