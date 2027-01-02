# Security

## What the module ensures

| Topic | Measure |
|---|---|
| TLS | with `UseTLS` the certificate including the host name is checked; an unknown issuer or wrong name ends the connection (verified in the test) |
| Oversized packets | are recognized from the length field before memory is allocated (`MaxPacketSize`) |
| Invalid data | every packet is checked for length, identifier and allowed values; violations end the connection |
| Waiting messages | limited by `MaxQueued` |
| Wrong password | no further attempts, so that no account gets locked |
| Random `ClientID` | from the cryptographic random generator |

## What the program must observe

1. **Without `UseTLS` everything goes over the network in the clear, including the password.** Outside an isolated
   network always use TLS.
2. **`AcceptUntrustedCertificates` for testing only.** For own certificates set `CertificateFile`.
3. **No passwords in the source code.** They can be read out of the program.
4. **Received messages are foreign input.** Whoever may send to the topic determines the content.
   Check values before they switch anything, go into a database (`?` parameters) or onto a web page.
5. **Set up permissions at the broker:** a separate login per device and only the topics it needs.
6. **Do not send switching commands with retain** if a later repetition would be dangerous: every device that
   reconnects gets the last command once more.
7. **QoS is not an end-to-end receipt.** `Published` means: the broker has the message. Whether the device has
   received and executed it must be reported back by the device itself.
