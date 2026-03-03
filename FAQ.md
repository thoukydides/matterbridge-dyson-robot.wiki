# Device Status and Error Codes

## Matter Protocol Support for Dyson Features

#### Why are Dyson error codes and the sleep timer not visible in my Matter controller?

<!-- INCLUDES: issue-1-749e issue-2-0212 -->
Dyson appliances report internal status, specific fault codes (such as `51C2`, `ercd`, `ste1`, or `iuh3`), and sleep timer data (`sltm`) via their MQTT stream. While the plugin identifies and parses these values for diagnostic purposes and to ensure clean logs, they are not surfaced as interactive controls or alerts in Matter controllers (such as the Home app).

This is because the Matter specification does not provide standardised clusters or attributes for reporting specific air purifier faults or a sleep timer. The plugin includes support for these fields in its internal definitions to provide a foundation for future compatibility if the Matter protocol expands.

<!-- EXCLUDED: issue-1-a002 -->
