### Enable WinRM
This is needed for wagent to remotely communicate to different hosts.
Also when using ansible would use "PyWinRM" inside so it would also require WinRM enabled.

> PS> **winrm quickconfig** (or abbr. winrm qc)
>
> _This will start winrm service and configure a listener for ports that
> send and receive WS-Management protocol messages._

### Enable Windows PowerShell remoting
Steps:
> PS> **Enable-PSRemoting -Force**

Now, to enable authentication you need to add remote hosts to list of trusted hosts.

To do so execute command:
>
> PS> **winrm set winrm/config/client/auth '@{Basic="true"}'**

> PS> **winrm set winrm/config/service/auth '@{Basic="true"}'**

> PS> **winrm set winrm/config/service '@{AllowUnencrypted="true"}'**

> PS> **winrm s winrm/config/client '@{TrustedHosts="*"}'**

> _**'*'** specifies access to all reachable hosts, otherwise remote computer hostname can also be specified._

> [windows]

> Hostname/IPAddress
>
>
> [windows:vars]

> ansible_user=UserName

> ansible_password=Passw0rd

> ansible_port=5985

> ansible_connection=winrm

> ansible_winrm_server_cert_validation=ignore