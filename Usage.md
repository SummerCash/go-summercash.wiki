## Joining the Testnet

### Source Code

```zsh
go run main.go
```

If installed via `go install`:

```zsh
go-summercash
```

### Binaries

#### Windows

```dos
.\go-summercash-win64.exe
```

#### MacOS

```zsh
./go-summercash-macOS
```

#### Raspbian

```zsh
./go-summercash-raspbian
```

## Flags

| Flag Name         | Flag Description                                            |
|-------------------|-------------------------------------------------------------|
| terminal          | Starts node with terminal.                                  |
| no-upnp           | Disables NAT mapping via UPnP.                              |
| rpc-port          | Launches node with specified RPC port.                      |
| forward-rpc       | Forces mapping of rpc-port on NAT.                          |
| rpc-address       | Prefers given address for RPC operations (i.e. --terminal). |
| data-dir          | Overrides default data directory.                           |
| node-port         | Sets preferred node operations port.                        |
| private-net       | Launches node in private network context.                   |
| silent            | Silences all fmt.Println calls.                             |
| exit-on-join      | Exists on join network (useful for CI tests).               |
| version           | Logs go-summercash version.                                 |
| bootstrap-node    | Prefers given bootstrap node address.                       |
| bootstrap         | Sets self as preferred bootstrap node.                      |
| silence-timestamp | Silences timestamps from logs.                              |
| network           | Allows communications only to peers with network.           |
