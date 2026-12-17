Project sections


Part A
1.  Subject + Networking
-> socket, bind, listen, accept, poll, reference cliet - irssi, HexChat

2.  Echo Server
-> one poll() loop, non-blocking fds, several clients at once.

3. Buffers + Parser 
-> one input & output buffer per client split on \r\n and handle partial messages

4. Registration 
-> PASS, NICK, USER, welcome replies, error codes




Part B: To be filled in when we're ready
5. Channels

6. Operators

7. Models


Part C: To be filled in when we're ready
8. Real Client Day

9. Break it

10. Defense

------------------------------------------------------------------------------------

Resources so far:
https://medium.com/@afatir.ahmedfatir/small-irc-server-ft-irc-42-network-7cee848de6f9
https://www.rfc-editor.org/info/rfc1459/


Some reccomendations:
RFC1459 with verified corrections
RFC 2811 - IRC Channel Management
RFC 2812 - IRC Client Protocol

The latter two were pubished in 2000 and update parts of the original 1993 specification. RFC 2812 is particularly relevant to ft_irc because it focuses on client-server communication.


Also netcat for debugging / tcp or udp listener on local port - listen for connextions/ testing open ports

Create a logger for IRC - it's built like vfprintf(perhaps?)


