### Enable WinRM
This is needed for wagent to remotely communicate to different hosts.
Also when using ansible ansible would use "PyWinRM" inside so it would also require WinRM enabled.

> PS> **winrm quickconfig** (or abbr. winrm qc)
>
_> This will start winrm service and configure a listener for ports that_
_> send and receive WS-Management protocol messages._