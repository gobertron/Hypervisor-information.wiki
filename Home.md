Welcome to the Hypervisor-information wiki!

How to Uninstall Hyper-V in the Command Prompt of Windows 10
in admin PS

Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All
then
DISM /Online /Disable-Feature:Microsoft-Hyper-V
then
bcdedit /set hypervisorlaunchtype off


Note: If you need to enable Hyper-V again, run bcdedit /set hypervisorlaunchtype on