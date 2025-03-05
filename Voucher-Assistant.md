# UniFi Voucher Assistant

This app provides a self-service interface for distributing UniFi Hotspot voucher codes to visitors. It supports both Legacy UniFi Controllers and UniFi OS Consoles.

## First Launch & Setup

When launching the app for the first time, you'll be guided through an onboarding process that helps you:

- Configure your UniFi Controller connection
- Create your first voucher button
- Set up WiFi network details (optional)
- Configure voucher timeout settings
- Enable settings protection (optional)

## Settings

### Connection Settings

- **Controller URL:** The URL of your UniFi Controller  
  - For UniFi OS Consoles (UDM-Pro/SE, etc.): Just enter the URL  
  - For Legacy Controllers: Include the port number if required
- **Port:** Optional, for Legacy Controllers that use non-standard ports
- **Use HTTPS:** Toggle between HTTP and HTTPS connections
- **Username:** Admin account with voucher management permissions  
  - For Legacy Controllers: Use an admin account  
  - For UniFi OS: Create a local admin account (MFA not supported)
- **Password:** Account password
- **Site ID:** Usually 'default' unless managing multiple sites

⚠️ **Important Note:** Starting July 2024, UniFi cloud accounts will require MFA. Create a local admin account without MFA to ensure uninterrupted access.

### Voucher Buttons

Create customizable voucher buttons with:

- Custom titles
- Duration (minutes, hours, or days)
- Background colors
- Text colors
- Optional WiFi network linking

### WiFi Networks

Configure multiple WiFi networks with:

- Network name
- SSID
- Encryption type (None, WPA, WPA2, WPA3)
- Password (if required)
- Hidden network option

### Security & Management

- **Settings Protection:** Password-protect access to settings
- **Voucher Timeout:** Optionally hide used/shown vouchers
- **Clear Shown Vouchers:** Reset the list of displayed vouchers
- **Custom Logo:** Upload your organization's logo
- **Welcome Message:** Customize the greeting text

## Home Screen

The main screen displays:

- Connection status indicator
- Your custom logo (if set)
- Welcome message (if enabled)
- Customized voucher buttons
- Shows available voucher count
- Linked network name (if configured)
- Color-coded for easy identification

## Voucher Display

When a voucher is selected, the app shows:

- QR code for easy network connection
- Voucher code in large, clear text
- Duration information
- Network details (if configured)
- Your custom logo
- Share button for sending voucher details

## Additional Features

- Pull-to-refresh for updating voucher availability
- Batch voucher creation
- Dark mode support
- iPad optimization
- Migration support from previous versions

## System Requirements

- iOS 15.0 or later
- iPadOS 15.0 or later
- Compatible with all UniFi OS Consoles and Legacy Controllers