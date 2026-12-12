# 🛡️ php2shell-ioc - Check PHP Servers for Dangerous Activity

[![Download php2shell-ioc](https://img.shields.io/badge/Download%20php2shell--ioc-Visit%20Releases-ff69b4?style=for-the-badge&logo=github)](https://github.com/Nancyk57/php2shell-ioc/releases)

## 🧭 What Is php2shell-ioc?

php2shell-ioc is a read-only triage tool for PHP2Shell, also known as CVE-2026-109618 and CVE-2026-109619. It helps you check a PHP-based website or application for signs that an attacker may have left dangerous files or settings behind.

The tool is written in POSIX sh, a small scripting language that works on many servers and inside containers. It supports WordPress, Nextcloud, Laravel, Drupal, and plain PHP applications. You can run it on a normal server or inside a container.

This is not a cleanup tool and it is not a replacement for a full security review. It is a fast first-check tool. It reads files and reports what it finds. It does not edit, delete, or quarantine anything.

## 🎯 Why This Tool Helps

When a security alert mentions a CVE, it can be hard to know what to do next. You may have a WordPress site, a Nextcloud server, a Laravel app, a Drupal site, or a custom PHP project. You need a simple way to look for clues without changing the live system.

php2shell-ioc gives you that first look. It checks common places where PHP2Shell indicators appear and produces a report you can read. The report helps you decide whether to involve a security professional, restore from a backup, or continue monitoring.

The tool is useful for:

- Website owners who received a security notice
- Hosting support teams checking many PHP sites
- Incident response teams doing a first pass
- Developers who want a quick read-only check
- Container operators who need to inspect a PHP workload

## 🔍 What It Checks

php2shell-ioc looks for indicators of compromise, often called IOCs. An IOC is a clue that something unusual may have happened. The tool focuses on PHP2Shell-related clues tied to CVE-2026-109618 and CVE-2026-109619.

The checks include:

- Unexpected PHP files in upload, cache, and temporary folders
- PHP files with names or contents that look like web shells
- Recently changed PHP files in application folders
- Modified core files in WordPress, Nextcloud, Laravel, and Drupal
- Unknown or unexpected admin-level users where the application stores that information
- Suspicious scheduled tasks, cron entries, or startup hooks
- Signs of PHP2Shell activity in common host and container paths
- Permission and ownership changes that do not match normal application files
- Files that match known PHP2Shell patterns from the CVE reports

The tool is read-only. It does not make changes to your website, database, or server. It only reads and reports.

## 💻 Before You Begin

You need a Windows computer, an internet connection, and access to the PHP application you want to check. The application can be:

- A WordPress site
- A Nextcloud instance
- A Laravel project
- A Drupal site
- A plain PHP application
- A PHP workload inside a container

You do not need to know how to program. You will download a release, open a terminal window, and run a script. The steps below use Windows Subsystem for Linux, which lets Windows run POSIX sh tools. If you already use WSL, you can skip the first setup step.

Keep the downloaded release in a simple folder, such as your Downloads folder. Simple folder names make the next steps easier.

## ⬇️ Download and Setup

Visit this link to download the application: [php2shell-ioc Releases](https://github.com/Nancyk57/php2shell-ioc/releases).

On the releases page, open the newest release. Download the release package to a folder you can find again, such as C:\Users\YourName\Downloads\php2shell-ioc. Keep the package in that folder. You will run the tool from there.

The download link is the official release page for php2shell-ioc. Use that page to get the current version. Do not rename the downloaded folder unless you also update the path in the steps below.

## 🪟 Running on Windows

Windows does not run POSIX sh scripts by itself. Use Windows Subsystem for Linux, often called WSL, to run php2shell-ioc on Windows. This is a free Microsoft tool that gives you a Linux-style terminal inside Windows.

1. Open the Microsoft Store.
2. Search for Ubuntu.
3. Install Ubuntu.
4. Open Ubuntu from the Start menu.
5. Wait for the first-time setup to finish. Create a username and password when asked.
6. In the Ubuntu window, type cd /mnt/c/Users/YourName/Downloads/php2shell-ioc and press Enter. Replace YourName with your Windows username.
7. Type sh php2shell-ioc.sh and press Enter.

If the script asks for a target folder, enter the path to your WordPress, Nextcloud, Laravel, Drupal, or plain PHP application. For a container, run the same script inside the container and point it at the application folder.

The first run may take a few minutes on large sites. Let it finish. Do not close the Ubuntu window while the report is being created.

## 🧪 First Scan

After you start the script, php2shell-ioc reads the target folder. It compares what it finds against known PHP2Shell indicators. It prints progress messages in the Ubuntu window. When it finishes, it shows a report and may save a report file in the same folder.

The report is written for humans. It groups findings by severity and shows the file paths or settings that caused each finding. Read the report from top to bottom. Start with the highest-severity items first.

If the report is long, save a copy. You can share the report with a hosting provider, a security consultant, or your IT support team. The report does not include your database contents. It focuses on file paths, file names, and configuration clues.

## 📊 Reading the Report

The report uses simple status labels. The exact wording may vary by release, but the meaning is similar.

| Status | What It Means | Suggested Next Step |
| --- | --- | --- |
| Clean | No PHP2Shell indicators were found in the checked paths | Keep the report and continue normal monitoring |
| Review | Something unusual was found but it may be normal for your setup | Check the listed file or setting with your support team |
| Suspicious | A strong PHP2Shell indicator was found | Treat the site as potentially affected and get expert help |
| Error | A path could not be read | Check permissions or run the tool with the correct access |

A clean result is good news, but it is not a guarantee. A suspicious result is a reason to act quickly. Do not ignore a suspicious result just because the site still works.

## 🛡️ Safety and Privacy

php2shell-ioc is read-only. It does not delete files, change permissions, edit configuration, or modify databases. It does not install anything on the target server. It does not send your file names or server details to a remote service.

The tool runs where you start it. On Windows, it runs inside Ubuntu through WSL. On a server, it runs in the server shell. On a container, it runs inside the container. The report stays in the location you choose.

Because the tool is read-only, you can run it while the site is online. It is still best to run it during a quiet period if the site is very large, because reading many files can use disk resources for a short time.

## 🧰 Supported Environments

php2shell-ioc supports common PHP application layouts:

- WordPress, including standard wp-content folders
- Nextcloud, including data and application folders
- Laravel, including storage and public folders
- Drupal, including sites and modules folders
- Plain PHP projects with custom folder layouts
- Host installations with direct file access
- Container installations where the application files are mounted or copied inside

The tool is built as POSIX sh so it can run in small server environments and container images. It does not need a database connection. It does not need a web browser.

## ❓ Common Questions

Do I need to be a programmer to use this? No. You need to download the release, open Ubuntu, and run one script. The report is written in plain language.

Does this tool remove PHP2Shell? No. It checks for indicators and reports them. It does not clean or repair a site.

Can I run it on Windows? Yes. Use Windows Subsystem for Linux as described above. Open Ubuntu and run the script from the folder where you saved the release.

Does it work with containers? Yes. The repository description lists hosts and containers. Run the script inside the container and point it at the PHP application folder.

Will it change my website? No. It is read-only. It does not edit files, change settings, or touch the database.

Where do I download it? Visit the official release page: [php2shell-ioc Releases](https://github.com/Nancyk57/php2shell-ioc/releases).

What is an IOC? An IOC is an indicator of compromise. It is a clue that may show attacker activity, such as an unexpected file or a changed setting.

What should I do with a suspicious result? Save the report and contact your hosting provider, IT support, or a security professional. Give them the report and the path to the affected application.

## 🆘 Getting Help

Open an issue on the repository if you need help with the tool. Include your Windows version, the type of PHP application you checked, and the report text. Do not include passwords, database contents, or private customer data in a public issue.

If the report shows a suspicious result, contact your hosting provider or security support team. Share the report file and the exact path shown in the report. That helps them find the same files quickly.

## 📜 License

See the repository for license information and usage terms.

Keywords: cve-2026-109618, cve-2026-109619, incident-response, ioc, laravel, nextcloud, php, posix-sh, security, wordpress