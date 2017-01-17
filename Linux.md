Linux has many different distributions - a lot of the information is common to all distributions though some may be specific to each.

#Ubuntu
#Useful commands

Find ip `dig TXT +short o-o.myaddr.l.google.com @ns1.google.com | awk -F'"' '{ print $2}'`

Port forward
```
sudo iptables -t nat -A PREROUTING -p tcp --dport 11080 -j REDIRECT --to-port 25
sudo iptables -t nat -I OUTPUT -p tcp -o lo --dport 11080 -j REDIRECT --to-ports 25
```

##Useful Directories

Many useful information can be found [here](http://www.tldp.org/LDP/sag/html/fs-background.html)

```
root:  /
   /bin  
   /etc  :  
       apache2/ - apache2.conf (file), mods-available, mods-enabled, sites-available, sites-enabled, ports.conf (file), 
              ???-enabled files symlinks to files in ???-available
              
   /usr  : 
   /tmp  all the temp files