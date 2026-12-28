# Late Data Detection Guard for Splunk

**Download:** [late-data-detection-guard-for-splunk_110.tgz](https://github.com/zmour/late_data_detection_guard_for_splunk/releases/latest)

Version 1.1.0 - Author: Ali Zemour (ali.zemour@gmail.com)

A detection that looks at the last 15 minutes misses events that arrive 20 minutes late: they are never searched. This app measures the gap between event time and index time per index and sourcetype (median, p95, max), matches it with the time window and schedule of each correlation search, flags the detections that leave a blind spot and proposes an index-time window (`_index_earliest`) and the `late_safe` macro to fix them. It also converts cron schedules to UTC.

## Installation
Install from Splunkbase (or *Apps > Install app from file*) on the search head. The app works right after installation: there is nothing to configure, every page detects the data it needs.

Splunk Enterprise or Splunk Cloud. ES optional (correlation searches are read when present).

## Pages
- **Overview**: flow map indexes → sourcetypes → detections at risk
- **Lag**: lag distribution per sourcetype
- **UTC**: schedules converted to UTC

## How to use it
1. Wait for the first measure (30 minutes) or run *Late Data - Measure lag* by hand.
2. Read the detections table: *high* means more than 10 minutes of blind spot.
3. Replace the time window of those detections with `` `late_safe(<window>)` `` as proposed in the *fix* column.
4. Enable the daily alert.

### Alerting
Every alert ships **disabled**. Open *Settings > Searches, reports, and alerts*, enable the ones you need and add actions:
- **Email**: built in, set the recipients.
- **Microsoft Teams**: use the built-in *Webhook* action with a Teams workflow URL.
- **ServiceNow event or incident**: install the *Splunk Add-on for ServiceNow* and add its *ServiceNow Event Integration* or *ServiceNow Incident Integration* action.

### Requirements and compatibility
Splunk Enterprise 9.2+ and Splunk Cloud Platform. The 3D flow map panel needs Dashboard Studio support for custom visualizations (Splunk Cloud 10.1.2507+ / Enterprise 10.2+); on older versions only that panel stays empty.

### Support
Developer supported. Contact: ali.zemour@gmail.com

## Third-party software
three.js (MIT), see LICENSES/three.js-LICENSE.txt.

## Release notes

### 1.1.0
- New icons.

## License

Apache-2.0. Bundled libraries keep their own license.
