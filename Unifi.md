## Unifi Controller

This is how I was running the controller when I had it in docker (now it runs on CloudKey Gen2 Plus)

```yaml
unifi:
  image: jacobalberty/unifi:stable
  restart: always
  ports:
    - "8080:8080"
    - "8443:8443"
    - "6789:6789"
    - "3478:3478/udp"
    - "10001:10001/udp"
    - "1900:1900/udp"
```

## Resources

- [DuckDNS configuration on USG](https://community.ubnt.com/t5/UniFi-Wireless/DuckDNS-configuration-on-USG/td-p/1609888)
- [DNS based LetsEncrypt Certificates on Cloud Key](https://atomicit.ca/kb/articles/how-to-use-lets-encrypt-ssl-certs-with-unifi-cloud-key/)
- [UniFi - Introduction to Antenna Radiation Patterns](https://help.ubnt.com/hc/en-us/articles/115012664088)
- [UniFi - UAP Antenna Radiation Patterns](https://help.ubnt.com/hc/en-us/articles/115005212927-UniFi-UAP-Antenna-Radiation-Patterns)