# azure-blob-mongo

Backs up MongoDB databases to Azure Blob Storage.

The Bun program connects to MongoDB, dumps the selected database and uploads the archive to an Azure container. It can run directly or as the published container image.

## Run

```bash
bun install
cp example.env .env   # fill in the connection and storage values
bun start
```

## Docker

```bash
bun run docker-build
bun run docker-run
```

See `example.env` for the storage account, container and MongoDB settings.

## License

MIT
