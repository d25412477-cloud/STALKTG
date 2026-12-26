# Akva for Android

Akva is an independent, unofficial Android messaging app based on the Telegram Android open-source client.

## Project status

This repository is being adapted for Akva. The application will use its own branding and application ID while connecting to the Telegram network through the Telegram API.

## Important setup

Before building a distributable APK:

1. Obtain an API ID and API hash for your own application from https://my.telegram.org.
2. Configure them as GitHub Actions secrets named `TG_API_ID` and `TG_API_HASH`.
3. Replace demo Firebase configuration and signing credentials with project-owned values where those services are enabled.
4. Review Telegram's API terms, security guidance, and the repository's GPL license obligations.

Do not commit API hashes, signing passwords, private keys, or other secrets to this repository.

## Build

The Android project uses Gradle and the GitHub Actions workflow in `.github/workflows/build.yml`. The workflow configuration must be checked against the selected build variant and available runner resources before relying on generated APKs.

## Upstream

This project is based on the Telegram for Android source code. Akva is unofficial and is not affiliated with Telegram.
