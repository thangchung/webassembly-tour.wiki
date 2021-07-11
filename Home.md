# Refs

- WebAssembly is a compilation target and not a programming language
- WebAssembly has problems with interactive files, threads, and sockets. So that we need WASI

## WAGI

- Build TODO app with the domain just likes https://github.com/featherhttp/tutorial/blob/master/Sample/TodoApi/Program.cs
- But it stores data local via using https://github.com/BurntSushi/rust-csv with CSV format, and we might need to mount volumes in
- I would like to try cosmosdb API (docker), not sure it works :p
  - https://github.com/Azure/azure-cosmos-db-emulator-docker/issues/27
  - https://stackoverflow.com/questions/55573965/how-to-start-cosmosdb-emulator-with-docker-compose
  - https://hub.docker.com/r/microsoft/azure-cosmosdb-emulator/
  - https://docs.microsoft.com/en-us/rest/api/cosmos-db/restful-interactions-with-cosmosdb-resources
  - https://docs.microsoft.com/en-us/azure/cosmos-db/linux-emulator

## wasm example

- https://www.katacoda.com/wasmcloud
- https://github.com/wasmCloud/tutorials
- https://github.com/jordan-rash/examples/tree/main/calculator

## wasm to graphql
- https://github.com/graphprotocol/graph-node

https://github.com/kawansoft/aceql-http
