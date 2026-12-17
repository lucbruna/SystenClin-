# Systenclin Privacy Policy

Effective date: December 16, 2026

Systenclin is a Windows desktop maintenance utility. This policy describes the information the application accesses, how it is used, and where it is stored.

## Information accessed

Depending on the features you choose, Systenclin may access browser history (URLs, page titles and visit details), download history, cookies, form/autofill records, site permissions, browser cache and saved-tab/session files. Supported browsers include Chrome, Edge, Firefox, Brave, Opera and Vivaldi.

The application may also access temporary-file locations and sizes, disk and volume information, installed application/package information, startup entries, processes, network-adapter information, Windows configuration and diagnostic information needed for the selected maintenance operation. It creates local settings, cleanup history, browser-database backups, application-list exports and crash reports.

## Purpose and local processing

This information is accessed to provide the feature the user invokes: preview or clean selected browser data, create or restore backups, manage Windows startup and maintenance settings, inspect disks and installed applications, or diagnose an application failure.

Systenclin does not require an account and does not provide cloud synchronization for browser contents. Browser data and locally generated reports are processed and stored on the user's computer. The developer does not receive browser history, cookies, form entries or local crash logs through the application's normal operation. Browser database backups are created locally before database cleanup. Sensitive categories such as cookies and form data are not selected by default.

## Storage

Application settings, browser-database backups, cleanup history, crash reports and generated power/battery reports are stored locally in the current Windows user's profile. Crash reports are rotated to keep the 20 most recent files. Browser databases remain in their normal browser profile locations. Temporary working copies used while reading browser databases are removed after use.

These files are not encrypted by Systenclin. Anyone with access to the Windows account or relevant files may be able to read them. Protect your Windows account and device.

## Sharing and third-party services

Systenclin does not sell personal information and does not send browser contents or local diagnostic reports to the developer as part of normal operation.

Some optional features invoke Windows tools or Windows Package Manager (winget). When the user requests application searches, updates, imports or installations, winget may communicate with its configured package sources and software publishers. Those services are governed by their own privacy terms. Systenclin may open a locally generated report in the default browser when requested.

The user controls whether to export, copy, restore or otherwise share files created by the application.

## User choices

The user decides whether to scan or clean browser data and which categories to select. A cleanup can be declined, and the application can be closed or uninstalled. Local backups, reports, settings, history and crash logs can be deleted by the user, subject to Windows file permissions. Deleting a browser backup means it can no longer be used by Systenclin to restore that database.

Cookies may contain session credentials; deleting them can sign the user out of websites. Form/autofill data and browsing history may be sensitive. Review previews and warnings before confirming cleanup.

## Children's privacy

Systenclin is a general-purpose Windows utility and is not designed to collect information from children or provide an online service to them.

## Security

Systenclin uses local file access and Windows permissions to perform the operations selected by the user. No software can guarantee absolute security. Keep Windows updated, use a protected account, and avoid sharing backups or diagnostic reports that may contain personal or system information.

## Changes

This policy may be updated when application features or data practices change. The current version is published in the Systenclin source repository. The effective date above indicates the latest revision.

## Contact

For privacy questions or requests, contact the maintainer through the [Systenclin GitHub issue tracker](https://github.com/lucbruna/SystenClin-/issues). Do not post browser databases, cookies, passwords or other sensitive information in a public issue.