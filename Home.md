SMBLibrary 1.0.5 - Free, Open Source, User-Mode SMB 1.0/CIFS 1.0 Server Library
SMBLibrary is an open-source C# SMB 1.0/CIFS 1.0 server implementation.
SMBLibrary gives .NET developers an easy way to share a directory / file system / virtual file system, with any client that supports the SMB protocol.
SMBLibrary shares can be accessed from any Windows version since Windows NT 4.0.
Supported CIFS / SMB transport methods:
• NetBIOS over TCP (port 139)
• Direct TCP hosting (port 445)
More details
Notes:
By default, Windows already use ports 139 and 445. there are several techniques to free / utilize those ports:
Method 1: Disable Windows File and Printer Sharing server completely:
Windows XP/2003:
1. For every network adapter: Uncheck 'File and Printer Sharing for Microsoft Networks".
2. Navigate to HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\NetBT\Parameters and set SMBDeviceEnabled to '0' (this will free port 445).
3. Reboot.
Windows 7/8/2008/2012:
Disable the "Server" service (p.s. "TCP\IP NETBIOS Helper" should be enabled).
Method 2: Use Windows File Sharing AND SMBLibrary:
Windows bind port 139 to the first IP addres of every adapter, while port 445 is bound globally.
This means that if you'll disable port 445 (or block it using a firewall), you'll be able to use a different service on port 139 for every IP address.
Additional Notes:
• To free port 139 for a given adapter, go to 'Internet Protocol (TCP/IP) Properties' > Advanced > WINS, and select 'Disable NetBIOS over TCP/IP'.
Uncheck 'File and Printer Sharing for Microsoft Networks' to ensure Windows will not answer to SMB traffic on port 445 for this adapter.
• It's important to note that disabling NetBIOS over TCP/IP will also disable NetBIOS name service for that adapter (a.k.a. WINS), This service uses UDP port 137.
SMBLibrary offers a name service of its own.
• You can install a virtual network adapter driver for Windows to be used solely with SMBLibrary:
- You can install the 'Microsoft Loopback adapter' and use it for server-only communication with SMBLibrary.
- A limited alternative is 'OpenVPN TAP-Windows Adapter' that can be used for client communication with SMBLibrary,
However, you will have to configure this adapter to use a separate network segment.
The driver installation can be downloaded from: https://openvpn.net/index.php/open-source/downloads.html
To get started, go to Adapter properties > 'Advanced' and set 'Media Status' to 'Always Connected'.
Windows 7/8/2008/2012:
• if you want localhost access from Windows explorer to work as expected, you must use port 445, you must also specify the IP address that you selected (\\127.0.0.1 or \\localhost will not work as expected).
Method 3: Use an IP address that is invisible to Windows File Sharing:
Using PCap.Net you can programmatically setup a virtual Network adapter and intercept SMB traffic (similar to how a virtual machine operates), You should use the ARP protocol to notify the network about the new IP address, and then process the incoming SMB traffic using SMBLibrary, good luck!
Using SMBLibrary:
Any directory / filesystem / object you wish to share must implement the IFileSystem interface.
You can share anything from actual directories to custom objects, as long as they expose a directory structure.
Warning:
The software may contain bugs and/or limitations that may result in data loss.
I take no responsibility for any data loss that may occur.
Contact
If an issue arises with this software, feel free to let me know (my email is shown below)
Download a compiled server implementation: (Dot-Net Framework 2.0 is required)
http://iknowu.duckdns.org/files/public/SMBLibrary/SMBServer_1.0.5.zip
Download the source code (C#):
http://iknowu.duckdns.org/files/public/SMBLibrary/SMBServer_1.0.5_Source.zip
feel free to contact me if you encounter any issue: tal.aloni.il@gmail.com
Tal Aloni