The server configuration is generated upon the first start of Open Shen.

## Settings
- `debug.enableDebug`: [false] - Enables debug mode.
- `debug.debugLevel`: [1] - The debug logging level.
- `debug.useRawPackets`: [false] - Uses raw packet responses ('.bin' files) instead of decoded packets ('.json' files).
- `debug.logPackets`: [false] - Saves a log of packets & their data to a file.
  - Requires `debug.enableDebug` to be enabled.
- `server.udpPort`: [22102] - This is the port the server will bind and listen on for UDP traffic.
- `server.clientVersion`: ["2.0"] - The Yuan Shen client version that the client is expected to be running.
  - This determines the packet IDs used by Open Shen.
- `logger.ignoredPacketIds`: [(blank array)] - A list of packet IDs that will be ignored when logging packets.
  - Requires `debug.logPackets` to be enabled.
- `data.dataProvider`: ["sqlite3"] - The data provider to use.
  - Data providers can be added by plugins.
  - The default data providers are: `sqlite3`, `mysql`, and `mongo`.
- `providerCredentials`: [{}] - This data is passed to the data provider when it is created.
  - Certain providers will require different values.
- `version`: [(current config version)] - The configuration version.
  - **DO NOT** change this, or your config will possibly reset.