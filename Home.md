# Welcome to the wsl2-display-config wiki!

## Purpose of this wiki
While trying to create a sample robotframework test case, faced with errors for the basic test case like opening a browser and closing a browser using the selenium plugin. The initial issues were due to the chromedriver not present etc. However, for the google chrome to be opened as a browser automatically from robotframework within the wsl2, many other changes were required. This page is an attempt to record those changes if they are required in future. 
## Reference
* https://www.gregbrisebois.com/posts/chromedriver-in-wsl2/
* https://stackoverflow.com/questions/61110603/how-to-set-up-working-x11-forwarding-on-wsl2
## Issues faced
With all the changes described above, things did not work as expected. When trying to run the robotframework test cases, the selenium driver will try to open the google chrome via the chrome driver, but nothing happens in the background. 
## Workaround/Solutions
* The first step was to install the xfce4 which has x11 as well. 
* Install VcXsrv in the windows machine
* Modify the inbound rules in the windows firewall to allow private IP subnets 
* Add a separate inbound rule for TCP port 6000 to the windows firewall in order to allow WSL access to the X server
* Export DISPLAY=$(cat /etc/resolv.conf | grep nameserver | awk '{print $2; exit;}'):0.0
With the above settings, was able to run the selenium based robot test case successfully. 


