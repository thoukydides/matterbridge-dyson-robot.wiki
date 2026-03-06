# Device Status and Error Codes

## Unsupported Dyson Devices and Features

#### Why does the plugin fail to start with an `Unexpected structure of Dyson cloud API response` error?

<!-- INCLUDES: issue-13-4830 -->
The `Unexpected structure of Dyson cloud API response` error occurs when the MyDyson cloud API returns data containing unknown firmware capabilities or unexpected device metadata. The plugin applies strict validation to API responses to ensure stability, but this can lead to failures when newer devices or features are introduced.

To resolve this, ensure you are running the latest version of the plugin, as support for new device capabilities and structural variations is frequently added. If the error persists, please provide a debug log so the new API structures can be correctly mapped.

#### What information should I collect to enable support for a new Dyson models?

<!-- INCLUDES: issue-13-7af7 issue-16-b67c -->
Most Dyson connected products use MQTT messages to control their basic functionality and provide status. Please use the `opendyson` tool to capture a full MQTT message log whilst exercising as much of the device's functionality as possible, e.g. adjusting every setting of an air purifier or performing a full clean with a robot vacuum:

* Install `opendyson`, e.g. if `Go` is installed and configured:  
  `go install github.com/libdyson-wg/opendyson`
* Login to your MyDyson account:  
  `opendyson login`
* Identify devices and retrieve their connection credentials:  
  `opendyson devices`
* Capture an MQTT message log:  
  `opendyson listen SERIALNUMBER` (with the device's actual serial number substituted)
* Paste or attach the output of `opendyson devices` and `opendyson listen` into the **Additional Information** section of the issue (as text, not a screenshot).

Dyson robot vacuums perform many operations (such as controlling zone cleaning and viewing cleaned area maps) via the MyDyson API instead of using MQTT messages. Please use a tool like Proxyman to capture examples of these HTTPS requests and their responses:

* Install [Proxyman](https://apps.apple.com/gb/app/proxyman/id1551292695). (The free edition is sufficient; the Proxyman Pro in-app purchases are not required.)
* Run `Proxyman`, and on its **More** tab:
  * Follow the "How to setup" instructions to install and trust the root certificate.
  * Under **SSL Proxying List** add `appapi.cp.dyson.com` and enable it.
  * Start the VPN. Ensure that `Ready to intercept` is displayed.
* Launch the MyDyson app.
* On Proxyman's **Home** tab search for and select `appapi.cp.dyson.com`. Ensure that requests are being captured and decoded.
* Switch back to the MyDyson app and try all of the robot vacuum's basic functionality, including:
  * Change the power level for an "All areas" clean.
  * Start an "All areas" clean.
  * Change the power level for a zone.
  * Start a clean of a single zone.
  * View the most recent cleaned area map.
* Return to Proxyman, and click on the cog icon above the list of messages, select **Share**, and then **Save to Files**. This will create a `.proxymanlogv2` file (a Zip archive containing a JSON representation of each captured request). Attach this to the issue. (Ensure that you attach the actual file, not a screenshot.)

#### Why are Dyson error codes and the sleep timer not visible in my Matter controller?

<!-- INCLUDES: issue-1-749e issue-2-a96e -->
Dyson appliances report internal status, specific fault codes (such as `51C2`, `ercd`, `ste1`, or `iuh3`), and sleep timer data (`sltm`) via their MQTT stream. While the plugin identifies and parses these values for diagnostic purposes and to ensure clean logs, they are not surfaced as interactive controls or alerts in Matter controllers (such as the Apple Home app).

The Matter specification does not provide standardised clusters or attributes for reporting specific air purifier hardware faults or a sleep timer. For detailed maintenance alerts or troubleshooting of specific hardware errors, you should refer to the MyDyson app or the device's physical display.

The plugin includes support for these fields in its internal definitions to provide a foundation for future compatibility if the Matter protocol expands. This ensures that the plugin can remain stable and keep the device reachable even when the appliance is reporting these internal codes.

## Matterbridge

#### Why does `matterbridge-dyson-robot` report an older version in logs after an update?

<!-- INCLUDES: issue-16-09f2 -->
Matterbridge might report that a plugin is up to date, but the plugin's own log entry during startup may show an older version number. This discrepancy occurs if Matterbridge is restarted before a plugin update has fully completed its installation or if the system is referencing a cached version of the plugin.

To ensure you are running the latest version:

1. Allow sufficient time for the update to fully install before restarting Matterbridge.
2. Check the version number reported in the log with a `[Dyson Robot]` prefix during startup; this is the definitive version of the plugin instance currently running.
3. If the issue persists, uninstall and then reinstall the `matterbridge-dyson-robot` plugin to clear any cached files or lingering older files.

<!-- EXCLUDED: issue-1-a002 issue-16-b5e2 -->
