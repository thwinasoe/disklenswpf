# DiskLens WPF 1.0.7

The title bar now displays the running application version to distinguish older windows. The --show-changes launch option opens Investigate directly. No comparison matching logic was changed in this release.

The empty state in the user's screenshot could not be reproduced in the current WPF view. An older 1.0.2 process remains open alongside current builds. Actual WPF view verification against the user's saved indexes (not only a service-level check) loaded three compatible C: scans and populated 1,000 rows out of 6,014 changes. Evidence includes the actual view render and diagnostic JSON in verification/v1.0.7. No scans or stored snapshots were changed. This evidence does not conclusively identify which window produced the screenshot.

Release build and actual WPF fixture/UI regression passed. A read-only --verify-live-comparison output-path option runs the real investigation view against saved history and produces diagnostics and a screenshot before closing its own window. The normal app launch stays open.
