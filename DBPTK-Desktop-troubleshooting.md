Troubleshooting page for DBPTK Desktop.

# Installation
Issues that occur on installation or first run.

## Windows
Issues when installing on Windows operative system.

### Microsoft Defender blocked installation

When running the DBPTK Desktop installer, you might be presented with the following screen:

![Unreconized app](images/dbptk-desktop-windows-unrecognized-1.png)

This warning is expected as the application is not code-signed.

To work around it, click the <u>More info</u> link and you will be presented with the following screen:

![Run anyway](images/dbptk-desktop-windows-unrecognized-2.png)

Then, client the button **Run anyway**.

After installation and application loading (which may time some time on the first run), you may be presented with the following screen:

![Firewall blocked](images/dbptk-desktop-windows-unrecognized-4.png)

By default, Windows blocks network access to new applications. As we will require access to the network to extract database content, select both "Private networks" and "Public networks" and click the button **Allow access**.

## macOS
Issues when installing on macOS operative system.

### "DBPTK Desktop" cannot be opened because the developer cannot be verified

This warning is expected as the application is not code-signed.

To solve it, see instructions on how to [open a Mac app from an unidentified developer](https://support.apple.com/en-gb/guide/mac-help/mh40616/mac).

