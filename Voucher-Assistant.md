This app allows the user to display Hotspot Codes for visitors in a self-service fashion.

# Settings
When launching the app for the first time, head to the settings page and setup the following:

## API Settings Tab
The different settings are:
- URL: This is the URL of the Unifi Controller. For UDM-Pro devices, you only have to specify the URL, no port number is needed. For controllers running on self-hosted hardware, you will need to enter the port number.
- Username: Enter in a username for an admin account that has permission to the Hotspot area.
- Password: Password for the above account.
- Site ID: this is the ID of the site you are managing. In most cases this will be 'default' (without quotes)
- Name of Network: For the QR Code to work properly, you must enter the Wi-Fi SSID here that guests are connecting to.
- Password Protected: This won't need to be on for Guest Networks that use a voucher based authentication.
- Encryption: If you have a password, then choose the appropriate encryption mode for your Wi-Fi network.
- Password: Password for the Wi-Fi network mentioned above.

- Use the Test Credentials button to make sure that the account can login.
- Test API: This runs a quick command to check if the system can get vouchers. You will see a list of voucher details if the call is successful.

<img src="https://github.com/hepburnsystems/hepburnsystems.github.io/assets/148224471/7281d9ea-9a1d-49a1-b45d-2d8c5cfcb772" width="450" height="1000">

## Customisation Tab

This page controls the colours and titles of the landing page buttons. You can enter in a title, then in the text box next to each button enter the corresponding duration of voucher. So if the first button is to print off Hour Codes, you'd set the title to "Hour" and then the duration in minutes to 60. Likewise, if the next button is for day codes, you enter the title of "Day" and then the duration of 1440.

<img src="https://github.com/hepburnsystems/hepburnsystems.github.io/assets/148224471/148224471/18248e29-af56-46f4-9499-ebcda9d19699" width="450" height="1000">

## Voucher Management

From this page you can create new batches of vouchers, clear the printed voucher list and set a password to protect your settings area.
### Clear Voucher List
- Since users can print their own code, you don't want to display a code that has been printed and used later. The app keeps track of printed codes so that it doesn't display them. If you have codes that have been printed out and lost or unused, you can clear this list and the app will display them again.

<img src="https://github.com/hepburnsystems/hepburnsystems.github.io/assets/148224471/148224471/f411197f-38e0-40c3-9279-f7dca53bf1bc" width="450" height="1000">

# Landing Page

There are three configurable buttons on the home page where you can set custom titles and set the duration of the vouchers:

In the sample image below you can see that there are three buttons, 30mins, Day, Month.
<img src="https://github.com/hepburnsystems/hepburnsystems.github.io/assets/148224471/148224471/c0bce399-0e23-40f3-986c-cd6206b1b68f" width="450" height="1000">

# Print Page

When a user chooses to print a voucher, you will see a new page displaying a QR Code for the configured guest network, the title of the voucher, a logo if uploaded and the voucher code:

![Print page](https://github.com/hepburnsystems/hepburnsystems.github.io/assets/148224471/95f108c0-3203-4aa6-9bc6-1ed96e5250c2)
