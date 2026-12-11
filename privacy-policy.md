# Privacy Policy — Time Tracker (CoreHR / Projects)

Last updated: December 11, 2026. Applies to version 2.5.0.

## Purpose
Time Tracker calculates unallocated working time and fills the existing hours and minutes fields in Projects. It does not automatically submit expense records.

## Data accessed and processed
The extension stores the employee ID entered by the user in Chrome local extension storage. It requests attendance information from CoreHR and reads expense report HTML from Projects for the configured employee ID, including a report covering the last 30 days. It extracts dates and time durations to calculate today's recorded expenses. The report may contain other corporate information, but the extension does not intentionally extract comments or financial amounts for its calculations.

## Authentication and sharing
Requests use the browser's existing authenticated sessions over HTTPS. The extension does not separately collect or store passwords or authentication tokens. Data is processed locally; requests are sent to the existing corporate services CoreHR and Projects. The extension has no developer-operated backend, advertising or analytics integrations. It does not sell user data or transfer it to unrelated third parties, or use it for credit decisions. Corporate services remain subject to their own privacy and retention policies.

## Retention and control
The employee ID remains in local extension storage until changed, cleared or the extension is uninstalled. Attendance and expense calculations are held temporarily in memory. Users can stop processing by disabling or uninstalling the extension. Removing the extension does not delete records held by corporate services.

## Limited Use
The extension's use of information is limited to its stated purpose and adheres to the Chrome Web Store User Data Policy, including the Limited Use requirements.

## Contact
For privacy questions, contact the developer using the support contact listed on the extension's Chrome Web Store listing.
