# go

Public SDKs: readable by anyone.

Go SDKs generated from SP's Protobuf schemas. Each folder `<name>/` is the Go module `sp.dev/sdk/<name>`, released by the tags `<name>/vX.Y.Z`:

```sh
go get sp.dev/sdk/<name>@latest
```

Each folder's `proto/` holds the schemas its version was generated from. The files are generated: a change made here by hand is replaced at the SDK's next release.
