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


