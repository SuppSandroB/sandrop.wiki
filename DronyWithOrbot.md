# How it works

Orbot can be used to create local SOCKS proxy.

Drony makes Orbot connection through corporate/school/company proxy if needed.

After that all traffic goes to Orbot SOCKS server. Also DNS traffic goes to Orbot DNS server. 


## How to setup

Make sure that android OS wifi proxy settings are None.

Not Manual and localhost 8020.

Drony currently only redirect traffic from vpn to Orbot.

Drony->Settings->Wifi->Enable local proxy chain

![Enable local proxy chain](http://3.bp.blogspot.com/-O-YSKkZ_Y3Y/VewVV3OHrhI/AAAAAAAAAho/gk2s1mAvw7U/s320/enable_local_proxy_chain.png)

Drony->Settings->Wifi->Edit local proxy chain

Enable Orbot as local proxy. Long press and select Enable. In not installed click Install to install it from Google Play.

![Enable Orbot as local proxy](http://4.bp.blogspot.com/-Rpjw6_jClx0/VewVc5iLxgI/AAAAAAAAAhw/Fu2ILWxRRS4/s320/enable_orbot_local_proxy.png)

Start Drony with VPN mode and start Orbot afterwards. 

![Start Drony](http://3.bp.blogspot.com/-zrw7u3Yd45Y/VMUM4N5sFTI/AAAAAAAAAds/PhzUjyMKFNo/s320/start_drony.png) ![Start Orbot](http://1.bp.blogspot.com/-Hz75feQWKJM/VMUM6PM4qYI/AAAAAAAAAd0/N9-HNvzntJQ/s320/start_orbot.png)

If all goes okey, Orbot will use Drony to create connection. 

![Notification if all set okey](http://2.bp.blogspot.com/-U8E-enG7Jqg/VMUM785StQI/AAAAAAAAAd8/X62JxvnJoZA/s320/notifications.png)
![Orbot working okey](http://1.bp.blogspot.com/-mfWkDAL1TGI/VMUM9oxo0JI/AAAAAAAAAeE/3YjN27-y6KA/s320/check_tor_chrome.png)

Now you need to make some rules that will have action result LOCAL CHAIN PROXY.

https://www.youtube.com/watch?v=s9ftK6S__bo

Drony will then redirect all other apps traffic to Orbot SOCKS server. 

